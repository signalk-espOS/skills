---
name: espos-firmware-project
description: "Start, build, configure, test and maintain an ESP-IDF firmware on espOS: new-repo setup (secrets, the ESP-IDF image from espOS's ghcr.io mirror in CI, Dependabot, the release App), the CMake prologue, sdkconfig layering, partition tables per flash size, the IDF version pin, the locked build wrapper and a warning gate, host tests, publishing live and dated Signal K data, bumping the espos submodule and its dependencies.lock, gating a target on a minimum espOS, and releasing through espOS's reusable workflows with GitHub-generated notes."
---

# A firmware on espOS

Verified against espOS v0.24.0 / ESP-IDF v6.0.3, late October 2026. Primary sources in the
espOS tree: `docs/development.md`, `docs/releasing.md`, `cmake/espos_project.cmake`,
`cmake/espos_version.cmake`, `scripts/build.sh`.

## Starting a new firmware repository

Building outside the project? `espos-own-firmware` is the end-to-end order of work
(own key, following espOS releases, several boards, the registry, the README); this
skill has the detail behind it.

There is no template repository. espOS deleted `espos-template` because it rotted
five releases behind. Start from an example CI builds on every release:
`idf.py create-project-from-example "signalk-espos/espos_core:from_registry"` (registry
consumer), or copy the gateway/cockpit layout for the submodule path below: add
`espos` as a submodule **at the latest release tag** (`git -C espos checkout vX.Y.Z`,
never a branch tip), copy `espos/.idf-version` to the repo root, and build only through
`espos/scripts/build.sh`.

### One-time repository settings (Settings → Actions, Secrets and variables)

| what | where | why |
|---|---|---|
| "Allow GitHub Actions to create and approve pull requests" | Settings → Actions → General | release-please and the espOS bump workflow open PRs; without it they fail with zero jobs |
| signing key, e.g. `<NAME>_SIGNING_KEY_PEM` | **Secret** | release builds refuse to run without it; see `espos-keys-ota-fleet` |
| `RELEASE_APP_ID`, `RELEASE_APP_PRIVATE_KEY` | **Secrets**, plus the App **installed on the repo** | the org's release App token: its pushes and PRs start CI (the workflow token's do not) and it may send the registry's `firmware-released` dispatch. The key alone gets a 404 from `create-github-app-token`; the NMEA gateway and bathy-bridge sat for days with no bump PR that way |
| `DOCKERHUB_USERNAME` | **Variable**, the Docker ID, *optional* | only for an ESP-IDF version espOS's mirror lacks (below): that one pull then runs logged in, so Docker Hub rate-limits per account instead of per shared runner IP |
| `DOCKERHUB_TOKEN` | **Secret**, *optional* | the read-only access token for that account |

### The ESP-IDF image in CI

`espressif/esp-idf-ci-action` runs the `espressif/idf:<version>` image. Pulled from
Docker Hub, it fails whole matrices with `429 Too Many Requests` when several
repositories build at once, logged in or not (espOS's own CI, 2026-12-21). espOS
therefore mirrors the version in its `.idf-version` to `ghcr.io/signalk-espos/idf`,
public and without a rate limit worth the name, and its `idf-image` action puts that
copy on the runner under the name `esp-idf-ci-action` looks for. A firmware that
follows espOS builds with the same version, so it never asks Docker Hub and needs no
Docker account at all.

* **Through espOS's reusable workflows** (`build-firmware.yml`, `release-firmware.yml`):
  nothing to do. They use the mirror themselves (espOS #437 and later; callers of
  `build-firmware.yml@main` have it at once, a `release-firmware.yml@vX.Y.Z` pin from
  the first release after that).
* **In your own workflow** (PR CI, a hand-rolled release job), before every
  `esp-idf-ci-action` step:

```yaml
- name: read pinned IDF version
  id: idf
  run: echo "version=$(cat .idf-version)" >> "$GITHUB_OUTPUT"

- name: ESP-IDF image
  uses: signalk-espOS/espOS/.github/actions/idf-image@b821df6a6b030140a9f682c7f70f7790ff644fe9 # main after v0.45.0
  with:
    version: ${{ steps.idf.outputs.version }}
    github-token: ''   # the mirror is public: no login, no token in the runner's Docker config
    dockerhub-username: ${{ vars.DOCKERHUB_USERNAME }}   # optional fallback
    dockerhub-token: ${{ secrets.DOCKERHUB_TOKEN }}

- uses: espressif/esp-idf-ci-action@9d38657f3d789ca759b2b37aaf5ceffbc42c4f0d # v1
  with:
    esp_idf_version: ${{ steps.idf.outputs.version }}
    target: ${{ matrix.target }}
    command: idf.py build
```

  Pin the action by commit like any other. Once a release tag contains it (the first
  after v0.45.0), a pin to that tag's commit works too, and a repository with espOS as
  a submodule can use `./espos/.github/actions/idf-image` after a checkout with
  submodules, which then moves with every submodule bump.

A version the mirror lacks (you pinned another IDF, or espOS has just moved and its
mirror run has not finished) comes from Docker Hub with a warning in the log. That is
the pull the Docker Hub pair is for (as is an unreachable ghcr.io, which falls back the same way). Set it if you pin your own IDF; it goes
wrong in three quiet ways, all seen on a real repo:

* **A token stored as an Actions *variable*.** `secrets.DOCKERHUB_TOKEN` then reads
  empty, the login fails quietly and the pull is anonymous. Variables are plain text
  in the settings page and are not masked in logs: a token that sat in one should be
  rotated.
* **The email instead of the Docker ID** as username. Logins with an access token want
  the Docker Hub username shown at the top of hub.docker.com.
* **A personal password instead of a token.** Create one at hub.docker.com → Account
  settings → Personal access tokens, scope **Public Repo Read-only**, since CI only pulls.

Forks and Dependabot PRs get no Actions secrets; they still pull the mirror, and only a
missing version falls back to an anonymous pull. A login in a caller does not reach a
reusable workflow's jobs, so espOS's `build-firmware.yml` and `release-firmware.yml`
take the two values as optional secrets (from v0.19.0; a pin to v0.18.1 or older
rejects them as undeclared secrets). Pass them next to the signing key if you set them:

```yaml
secrets:
  signing_key: ${{ secrets.SIGNING_KEY_PEM }}
  dockerhub_username: ${{ vars.DOCKERHUB_USERNAME }}   # optional; or secrets.*, wherever it lives
  dockerhub_token: ${{ secrets.DOCKERHUB_TOKEN }}      # optional
```

### Action pins and Dependabot

Pin actions by commit SHA and add a Dependabot entry for them, or pins go stale
unnoticed (the gateway's `docker/login-action` v3 printed a `punycode` deprecation
warning on every run until it was bumped by hand). Not `gitsubmodule` for `espos/`:
it follows espOS `main`, not release tags; `track-espos.yml` (below) does that job. The entry:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule: { interval: weekly }
```

### Gating a target on a minimum espOS

When a target only works from some espOS release on (the ESP32-C5 BLE gateway needs
espOS ≥ 0.18.0), refuse the build rather than trusting merge order. Otherwise a
release cut before the submodule bump ships an image that boots and misbehaves:

```cmake
project(my_firmware)
idf_build_get_property(_target IDF_TARGET)
file(STRINGS "${CMAKE_CURRENT_LIST_DIR}/espos/version.txt" _espos_version LIMIT_COUNT 1)
if(_target STREQUAL "esp32c5" AND _espos_version VERSION_LESS "0.18.0")
    message(FATAL_ERROR "my-firmware on esp32c5 needs espOS >= 0.18.0; espos is at ${_espos_version}")
endif()
```

The target's CI leg stays red until the bump lands, which is the point.

## Two ways to consume espOS

**Submodule (the normal path, all in-house firmware).** `espos/` is a submodule pinned by
SHA. Root `CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.22)
include("${CMAKE_CURRENT_LIST_DIR}/espos/cmake/espos_project.cmake")  # includes IDF's project.cmake; don't include both
espos_project_prologue(NAME "my-firmware"
                       PARTITIONS "${ESPOS_PARTITIONS_DIR}/16mb.csv"
                       COMPONENTS espos_ble espos_eth)              # optional components
project(my_firmware)          # this name is the registry "app" and the OTA project check
espos_project_ui_partition()  # after project(), always: also packs the web UI into storage.bin
```

Prologue arguments: `NAME`, `PARTITIONS` (default 4 MB table), `COMPONENTS`,
`SIGNING_KEY`, `PROFILE` (`release`|`debug`, `-DESPOS_PROFILE=` wins),
`IDF_VERSION_FILE`. It sets `PROJECT_VER` from `git describe --tags --dirty` (fallback
`version.txt`), turns on `MINIMAL_BUILD`, manages the signing key and assembles sdkconfig
defaults.

**Optional components are excluded unless named in `COMPONENTS`:** `espos_ble espos_eth
espos_n2k espos_nmea0183 espos_power espos_prov espos_sdlog espos_voice espos_audio
espos_usb_storage` (the list in `cmake/espos_project.cmake`). `espos_start()` only starts
what is in the build, so dropping one is silent: no BLE gateway, no Ethernet on a PoE P4.
A name that is not on the list fails configure; `espos_voice` brings `espos_audio` along.
Also list them in `main/CMakeLists.txt` `PRIV_REQUIRES`. Installed from the registry,
`REQUIRES` alone is enough.

Added in 0.20.0:

* `espos_nmea0183`: NMEA 0183 sentences off a UART, checksummed, decoded into Signal K
  units and published (GPS, compass, depth). `docs/nmea0183.md`.
* `espos_sdlog`: a microSD card over SDMMC or SPI and power-cut-safe sessions of rows,
  each closed with a row count and sha256. The card's FatFs has no long file names, so
  every file name is 8.3. `docs/sdlog.md`.
* `espos_usb_storage`: exports a microSD card over USB device mode to a chartplotter or
  PC and follows the append-only files the host writes; espOS never writes to the card
  while it is exported. ESP32-P4 and ESP32-S3 only. `docs/usb-storage.md`.

**Registry (third parties, `espos-release-test`).**
`idf.py create-project-from-example "signalk-espos/espos_core:from_registry"` or
`idf.py add-dependency "signalk-espos/espos_sk^0.15"`. No prologue (`cmake/` ships in no
archive), so the project carries its own `partitions.csv`, `sdkconfig.defaults`,
`.idf-version`, `version.txt` and a hand-made signing key;
`espos_core/project_include.cmake` fails configure and prints the missing lines.

## Publishing to Signal K: live data only

`espos_sk_publish_*` sends deltas under `vessels.self`, stamped with the wall-clock time
when the batching window closes. Deltas are for **live** data: signalk-server keeps a
delta's timestamp but its full model overwrites the latest value without comparing
timestamps, so replaying recorded data walks every plugin and client back through old
values. Recorded data (an SD backlog, a chartplotter's log files) goes to its consumer as
a batch upload, not as deltas. The offline ring is the one bounded exception: it holds a
short outage and ends on current values.

A device that measures for **another vessel** (a dinghy reporting to the mothership's
server) publishes with `espos_sk_publish_{number,string,bool,json}_ctx(context, ...)`,
from espOS 0.21.0 (#233). `espos_sk_vessel_context()` returns the
device's own `vessels.urn:mrn:signalk:uuid:<uuid>`, generated once and kept in NVS
(`skstate`/`vessel_id`, separate from the access-request client id), and the status JSON
reports it as `vessel_context`. One batch holds up to four contexts and sends one delta
per context. Never use an MMSI context for a vessel without its own AIS. Details in
`docs/signalk.md`, "Delta stream".

Three later additions, all in `docs/signalk.md`:

* **A time of its own** (0.22.0, #236): `espos_sk_publish_*_ctx_at(context, path,
  value, at_ms)` dates a value in unix milliseconds, for a sample held through a short
  dropout or one the sensor stamped itself. A time before 2000 is refused, since it is
  uptime or seconds passed by mistake. It does not make history replay safe: the
  server still overwrites, and signalk-questdb and signalk-to-influxdb2 (by default)
  stamp rows with their arrival time.
* **Backpressure** (0.23.0, #238): `espos_sk_set_no_drop(true)` (or
  `espos_sk_delta_cfg_t.no_drop`) makes a window-closing publish against a full ring
  return `ESP_ERR_NO_MEM` instead of dropping the oldest message, so a caller can pace
  itself. `espos_sk_delta_flush()` returns `esp_err_t` since then. It is backpressure,
  not durability: nothing acknowledges a delta. Turn it off again for live values.
* **Window size** (0.24.0, #243): `CONFIG_ESPOS_SK_PENDING_MAX` (default 32, range
  4–32) caps the values one batching window holds. Each slot is about 370 bytes of one
  allocation, so lower it on a board short of internal RAM.

## sdkconfig layering (later wins)

1. `espos/sdkconfig.d/espos.defaults` (+ `.esp32`, `.esp32p4`; the P4 file hard-wires the
   Waveshare SDIO pins for the C6 co-processor; other P4 boards must override). Since
   0.21.0 it builds for size (`-Os`, espOS #234), about 12 % smaller than IDF's `-Og`,
   which keeps the C5 and C6 images at ~82 % of the 4 MB table's slots; espOS CI fails an
   image over 90 %. Images grow in 64 KB pages, so 1.3 KB of new code can be what
   crosses the line.
2. `espos/sdkconfig.d/<profile>.defaults`: **`release` burns flash-encryption eFuses,
   one-way.** `debug` adds heap poisoning, stack checks, debug logging, and builds with
   `-Og` (since 0.21.0) so a debugger sees the variables.
3. project `sdkconfig.defaults` (+ `.<target>`): only what differs from espOS
4. `sdkconfig.local`: git-ignored bench overrides (board choice, local tweaks)
5. generated partition + flash-size fragment, then the signing fragment

**Defaults reach a fresh `sdkconfig` only.** Delete `build*/sdkconfig` after changing any
of them. An explicit `-DSDKCONFIG_DEFAULTS=` replaces layers 1–4 (only the partition
fragment survives), which silently drops `espos.defaults`; prologue projects pick variants
through `sdkconfig.local` instead.

## Partitions

Bundled tables `${ESPOS_PARTITIONS_DIR}/{4,8,16}mb.csv`: nvs, otadata, phy, nvs_keys,
coredump, `ota_0`/`ota_1`, LittleFS `storage`. A project table sets **no flash
size**, so a 16 MB custom table also needs `CONFIG_ESPTOOLPY_FLASHSIZE_16MB=y`, or the
4 MB fallback applies.

**One table per flash size, never one per board.** What makes that work (checked in
ESP-IDF 6.0.3, `esp_system/port/cpu_start.c`, `spi_flash/esp_flash_spi_init.c`):

* The app depends on no table. It finds partitions by name, and the flash size it
  uses is the **bootloader** header's, which esptool rewrites at merge time. So one
  build per chip serves every flash size; nothing is recompiled per size.
* A header naming more flash than the chip has stops the app at boot ("Detected size
  smaller than the size in the binary image header"). A 16 MB-layout image written to
  an 8 MB board flashes fine and never starts. Hence one image per size.
* An OTA writes only the idle app slot. The table, `nvs` (settings, WiFi, token,
  keys), `nvs_keys` and `storage` survive every update. A table change reaches only
  boards flashed over USB, and changing offsets in a shipped table does **not** break
  OTA for boards on the old one, as long as the image still fits their slots.
* The OTA image is one file for every board of a chip, so it must fit the smallest
  app slot of every table ever offered for that chip. Too-small slots are the
  expensive mistake: only a USB reflash moves a board off them (the C5's 2.5 MB slots).

Rules:

1. Release with espOS's `flash_tables` (`build-firmware.yml` input, or a key per
   `release-firmware.yml` build, espOS #223): `"4mb 8mb 16mb"` lays the same build
   out with each bundled table as `<name>-<tag>-merged-<size>.bin`; `"8mb=own.csv"`
   names your own. The build fails if the app does not fit a table's slots, if
   `nvs` would shrink or vanish, or if a non-LittleFS data partition changes size.
   The registry lists them as `mergedByFlash`; the flasher reads the chip and writes
   the largest that fits.
2. Offer a size only where the app stays under ~90 % of its slots (Bluedroid images,
   ~2 MB, skip 4 MB's 1728 KB slots) and set the registry's `flashMinBytes` to the
   smallest size offered.
3. Boards with 32 MB use the 16 MB table: flash past 16 MB needs 32-bit addressing,
   which ESP-IDF refuses on ESP32-P4 v0.x and calls high-risk on the C6.
4. `nvs` is 128K in every bundled table from espOS #224 (48K before; boards flashed
   then keep it). Keep it the same size in every table a project offers.
5. Bring your own table only for an extra partition (the cockpit's wake-word `model`
   and `layout`). Then give each flash size its own CSV, keep non-LittleFS data
   partitions the same size in all of them, and pass them as `SIZE=CSV`.
6. Never resize the table over the air. ESP-IDF can, but a power cut during the
   write leaves a board only a USB flash revives.

## IDF version: a strict pin, not "latest"

`espos/.idf-version` (now `v6.1.1`) is the pin; `cmake/espos_version.cmake` allows
`[ESPOS_IDF_MIN, ESPOS_IDF_MAX_EXCL)` = `[6.1.0, 6.2.0)` with a warning off the exact pin
and a fatal error outside (escape: `-DESPOS_ALLOW_IDF_MISMATCH=1`). A consumer's own
`.idf-version` must equal espOS's. Moving to a newer IDF is its own espOS PR (pin + range
+ `from_registry/.idf-version` + CI); consumers follow by bumping espOS, and move their
`.idf-version` in the same PR. espOS's `idf-image.yml` copies a new pin to the ghcr.io
mirror when it reaches main; an IDF bump PR dispatches it by hand first, or its builds
fall back to Docker Hub.
`tools/espos_idf_updates.py` reports newer IDF releases (patch: move `.idf-version`;
minor: also `ESPOS_IDF_MAX_EXCL` and the manifests' range), and
`tools/espos_registry_updates.py` with `dependency-drift.yml` covers registry components.

espOS builds only on **tagged** IDF releases: fixes sitting on a `release/v6.x` branch
(and Espressif's `release-v6.x` Docker image built from it) are untagged snapshots, so
espOS waits for the next tag, which the drift check reports as an issue.

## Building

```bash
. ~/esp-idf-$(cat .idf-version)/export.sh    # the version in .idf-version
git submodule update --init --recursive      # cloud checkouts arrive with espos/ empty
espos/scripts/build.sh -B build-esp32p4 -DSDKCONFIG=build-esp32p4/sdkconfig \
    -DIDF_TARGET=esp32p4 build               # one build dir per target
espos/scripts/build.sh -B build-esp32p4 -p /dev/ttyACM0 flash monitor
```

Always the wrapper, never bare `idf.py build`: one per-user lock for every espOS project
on the machine, `nice`/`ionice`, half the cores (`BUILD_JOBS`), one job under 3 GB free,
`BUILD_NOWAIT=1` to fail instead of queueing. CI needs `fetch-depth: 0`, or
`git describe` breaks and so does the version the device reports.

Not every warning fails the build. IDF builds with `-Werror=all` but exempts a few
(`-Wno-error=` for unused functions and variables and deprecated declarations), and
CMake and linker warnings are never errors, so `idf.py build` succeeds with them. For a zero-warnings rule, keep the log and gate on
it, as `espos-bathy-bridge`'s `ci.yml` does: `set -o pipefail; idf.py build 2>&1 | tee
build.log`, then fail on any `warning:` line or `CMake Warning` block except the
expected "generating a development RSA-3072 signing key" (CMake wraps that text over
several lines, so read each block with the lines after it).

## Testing

* espOS host tests (linux target, `libbsd-dev`): `test/host/run_all.sh [project…]`;
  `espos_httpd_test/run_test.py` drives the real REST server. Fuzz: `test/fuzz/run.sh`.
* Python tools: `python3 -m unittest discover -s tools -p 'test_*.py'`.
* Format: `scripts/check_format.sh --fix` (clang-format; C 4-space, C++ Google 2-space).
* Firmware repos have no host tests: verify on the device via
  `curl http://<dev>/api/v1/logs?limit=200`, `/api/v1/system/info` (`last_reset`),
  `/api/v1/ota/status`.
* Web UI: `cd espOS/ui && npm ci && npm run dev` (mock server); `npm run build` rewrites
  the committed `components/espos_httpd/ui-dist/`, and CI fails on a stale bundle.
  `docs/rest-api.md` and `ui/mock/server.ts` change together. **A Dependabot bump of
  the UI's npm dependencies fails CI the same way.** Dependabot edits only
  `package.json` and the lock, so commit a rebuilt bundle on top of its PR. Since
  espOS 0.17.3 the bundle is also built into the app image (`CONFIG_ESPOS_HTTPD_UI_EMBED`,
  about 25 KiB) and served ahead of `storage`, so an OTA brings the matching page. A
  project that passes its own UI with `espos_project_ui_partition(DIR ...)` is still
  served from `storage`, which only a USB flash rewrites;
  `GET /api/v1/system/info` → `ui` reports `embedded`, `storage` or `placeholder`.

## Bumping espOS in a firmware

```bash
git -C espos fetch --tags && git -C espos checkout vX.Y.Z   # --tags or describe drifts
idf.py reconfigure            # regenerates dependencies.lock where it is committed
git commit -am "chore: bump espos to vX.Y.Z"   # "chore!:" when espOS broke API
```

* A `chore:` bump cuts no firmware release; `track-espos.yml` titles its PRs
  `fix: bump espOS to vX.Y.Z` so release-please proposes one. Use `fix:` when boats
  should get the espOS fixes.
* Cockpit commits `dependencies.lock`; the gateway git-ignores it. Use `reconfigure`,
  **not** `update-dependencies`, so unrelated components do not ride along.
* Cockpit's `track-espos.yml` does this daily from espOS `releases/latest` and dispatches a
  signed firmware build on the branch. If the lock solve fails it still opens a PR titled
  "…dependencies.lock not regenerated": merge main into the branch, `idf.py reconfigure`,
  commit the lock, **retitle**, then merge.
* Copy `.idf-version` from espOS when it changes.
* espOS's own release PR bumps every `espos_*` manifest; `scripts/regen_lock.sh`
  regenerates `dependencies.lock` for it (the `release-lock` job does this in CI). A
  `chore(deps)` merge on espOS `main` can still leave the release branch's lock
  conflicting: merge `main` into the release branch, run `scripts/regen_lock.sh`,
  commit. A manual release-please run does not help, as it leaves a branch whose notes
  did not change alone.
* The espOS release PR's lock check is red on release-please's first commit; that is
  expected. Merge it only once the `release-lock` job has pushed the regenerated lock
  and CI on that commit is green. Merging early left `main` red after 0.16.0, 0.17.0
  and 0.22.0, each fixed by a separate `regen_lock.sh` PR.

## Releasing

release-please opens `chore: release x.y.z`; merging it tags and releases, then the
firmware workflow builds, signs and attaches `-merged.bin` (USB, full flash) and
`-ota.bin` per target/board and mirrors them to the orphan `release-assets` branch (CORS,
see `espos-firmware-releases`). Prefer espOS's reusable workflow for new projects:

```yaml
uses: signalk-espOS/espOS/.github/workflows/release-firmware.yml@vX.Y.Z  # pin a tag
with: { name: my-fw, builds: '[{"target":"esp32c6"},{"target":"esp32"}]', tag: "${{ … }}" }
secrets: { signing_key: "${{ secrets.SIGNING_KEY_PEM }}" }  # inherit does not cross orgs
permissions: { contents: write }
```

Assets: `<name>-<board|target>-<tag>-{merged,ota}.bin`. A `builds` entry's
`sdkconfig_defaults` is added to espOS's defaults (`ESPOS_EXTRA_SDKCONFIG_DEFAULTS`) from
v0.19.0; up to v0.18.1 it replaced them, signed-update
settings included, so older pins select the board another way (`espos-own-firmware`). Today the gateway calls
`build-firmware.yml@main` with its own mirror job and the cockpit builds fully inline;
migrating either changes asset names, so update its registry regex in the same breath.
Release repos need "Allow GitHub Actions to create pull requests" on, or release-please
fails with zero jobs. Tags are plain `vX.Y.Z`; betas use the GitHub prerelease flag.

Release-please settings every firmware repo needs:

* **A first release at 0.1.0** needs `"initial-version": "0.1.0"` in the config.
  `bump-minor-pre-major` alone still proposed 1.0.0 for the NMEA gateway, because no
  earlier release existed.
* **GitHub-generated notes**, as espOS and the newer firmware repos do: release-please
  takes the notes GitHub generates (each PR's title, author and link), sorted by a
  label that `label-by-title.yml` sets from the title's type (`.github/release.yml`:
  `feat` → Added, `fix`/`revert` → Fixed, `perf`/`refactor` → Changed; `docs`,
  `build`, `ci`, `test`, `chore` stay out). Its run is gated so that only a push with a
  user-facing change (or the release PR's own merge) runs it; otherwise every docs
  commit would propose a release. After changing the release configuration, run
  release-please by hand. A PR from a fork is not labelled (read-only token).
* **Squash-merge only**, the release PR included. A merge commit and the branch
  commits under it are read as separate changes, which doubled the NMEA gateway's
  0.2.0 notes and dropped the PR numbers.
* `pr-title.yml` exempts bots from the 50-character subject limit (bathy-bridge #5:
  `subjectPattern` picks `^(?![A-Z]).+$` when `github.event.pull_request.user.type` is
  `Bot`). Dependabot names the package and both versions and cannot be told to
  shorten them, so its PRs were red from the start.

espOS itself releases the same way, then `publish.yml` uploads every component to the ESP
Component Registry via OIDC (`gh workflow run publish.yml -f dry_run=true` to rehearse).
Registry versions are immutable: yank, never delete.

## Related

`espos-ecosystem`, `espos-keys-ota-fleet`, `espos-memory-budget`,
`espos-registry-components`, `espos-firmware-releases`.
