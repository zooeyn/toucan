# Toucan2 (ZMK) firmware

ZMK user config for a beekeeb Toucan2 split: left = central + nice_view_gem display, right = peripheral + tps43 trackpad over I2C0. Builds via `.github/workflows/build.yml` on `zooeyn/toucan`.

## Pins (bump together)
- `config/west.yml` → `zmk` revision: **`v0.3`** (branch, not a SHA)
- `.github/workflows/build.yml` → `build-user-config.yml@v0.3`
- Modules `zmk_driver_azoteq`, `zmk-input-zoom` track beekeeb `main`
- `build.yaml` board is **`seeeduino_xiao_ble`** for all three targets

## Reverted: ZMK main + LVGL 9 port (do not repeat blind)
`e29e683` moved to ZMK main `08a86e66` + Zephyr 4.1 + LVGL 9.3 and ported nice_view_gem to the layer-based canvas API. **It broke the left half on hardware and was reverted in `972084a`** (tree identical to `ba47e95`).

Symptom: new firmware → no display and **no BLE advertising at all**; UF2 bootloader still reachable (double-tap reset), old v0.3 image restores both. Observed once, on one flash of the new image.

Ruled out by measurement, not theory:
- Flash placement: UF2 base `0x27000`, family `0xada52840` — same as the working v0.3 build, so the bootloader accepts it.
- Build/config: `CONFIG_ZMK_DISPLAY=y`, `LVGL=9.3.0`, `NICE_VIEW_WIDGET_STATUS=y`, `ZMK_DISPLAY_STATUS_SCREEN_CUSTOM=y`, `LV_COLOR_DEPTH_1`, canvas L8, chosen `zephyr,display=&nice_view`; `ls0xx` driver linked and inits at `POST_KERNEL`; status screen function linked.
- Widget code is structurally identical to upstream `M165437/nice-view-gem` main (L8 canvas + `lv_canvas_init_layer`/`draw_*`/`finish_layer`, 8192 pool).

Not root-caused. Key inference to start from: BLE init is `SYS_INIT(..., APPLICATION, 50)` and USB init priority 96, both **before** `main()`, and `main()` only runs `settings_load()` then `zmk_display_init()`. "Never appeared in the host BT list" ⇒ the app faults at/before early boot, not lazily inside a later draw. Live suspects: dedicated display work queue stack (ZMK default **3072**, LVGL 9 draw is deeper than 8.x), `LV_Z_MEM_POOL_SIZE` (**8192**), and the Zephyr 4.1 / LVGL 9 glue itself.

Next probe if retried — bisect on device, one flash per step: `-DCONFIG_TOUCAN_STATUS_SCREEN=0` (simple battery/layer/output widgets, same screen.c/util.c/LVGL core) → then display thread stack 8192 + pool 16384 → then try to get a backtrace. **Not over USB on the right half**: ZMK forces `ZMK_USB=n` on a peripheral (the `toucan_right` CI log shows `ZMK_USB ... assigned 'y' but got 'n'`), so `/dev/cu.usbmodem*` never appears for it. The right half's only windows are the XIAO bootloader drive on double-tap reset and the central's status screen — `R <pct>` is drawn only while the split link is up (central emits `battery_p = 0` on disconnect).

## Local build (no toolchain installed; Docker is the check)
CI image is arm64-native and matches GitHub Actions:
```
docker run --rm -v /tmp/toucan-build:/work -v ~/toucan:/repo -w /work \
  zmkfirmware/zmk-build-arm:stable bash -lc '
  west zephyr-export   # required every run: ~/.cmake is ephemeral
  west build -p -s zmk/app -d build/left -b seeeduino_xiao_ble -- \
    -DSHIELD="toucan_left nice_view_gem" -DZMK_CONFIG=/repo/config \
    -DZMK_EXTRA_MODULES=/repo -DCONFIG_ZMK_STUDIO=y'
```
- Always `-DZMK_CONFIG=/repo/config`, never `/work/config`: the workspace copy is the west manifest snapshot and its `toucan.keymap` can be stale. Extras (`toucan_left.conf`/`toucan_right.conf`) survive either way because the shield-directory copies merge on their own and are byte-identical to `config/`.
- `/tmp/toucan-build` is checked out at ZMK main `08a86e66` from the reverted attempt; it needs `west update` to `v0.3` (or a fresh workspace) before it can build this tree.
- Quote the shield list; `-DSHIELD=toucan_left nice_view_gem` unquoted silently drops `nice_view_gem` and the display is compiled out (`SHIELD:STRING` in `CMakeCache.txt` is the tell).

## Duplicate files — edit the `config/` copies
`config/toucan.keymap` (live) overrides `boards/shields/toucan/toucan.keymap` (stale). `config/*.conf` and `boards/shields/toucan/*.conf` are identical; `config/` is the one CI reads.

## Symptom → cause map (v0.3 pin)
|Symptom|Cause|
|---|---|
|Right half wedges/stalls when trackpad is used while keys are held|zmk#3110 peripheral input-report deadlock — **live on v0.3**, no config-only fix. That is what the reverted main bump was for.|
|Central hard-locks only when an `input-processor-behaviors` fires|zmk#3212 input-thread stack overrun; covered by `CONFIG_INPUT_THREAD_STACK_SIZE=4096` in both confs.|
|Layer 4 (`is_touching_processor` → `&mo 4`) stuck after trackpad use|Consequence of a dropped `INPUT_BTN_TOUCH` release over the unreliable input-split notify (inference, not observed).|
|Display blank/wrong|Not applicable on v0.3 (LVGL 8 widgets). See the reverted-port section before touching the display again.|
|P0.09/P0.10 dead as matrix columns|Only a Zephyr 4.x problem. The `&uicr { nfct-pins-as-gpios; };` hunk existed only in the reverted commit; the v0.3 tree has no nfct reference.|

## Procedure
1. Read the exact symptom (right-half lag vs full wedge vs BT reconnect) — it selects the row above.
2. Verify against the pinned revision, not a branch: `gh api "repos/zmkfirmware/zmk/contents/<path>?ref=v0.3" --jq .content | base64 -d`.
3. Search issues: `gh api -X GET search/issues -f q='repo:zmkfirmware/zmk <words>'`.
4. Build all three targets locally in Docker after any change; report per-target exit codes plus RAM/FLASH usage. Don't poll a running build — its result is delivered.
5. No config-only workaround exists for core-source bugs — say so instead of tuning `CONF` knobs.
6. CI: push runs on `main` do fire (verified 11-26 and 11-30). **Always pass `-R zooeyn/toucan`**: `gh` otherwise resolves to the `upstream` remote (`beekeeb/zmk-keyboard-toucan2`), whose runs read as "no run was triggered" — twice now, and both times it nearly triggered a needless rebuild. So: `gh run list -R zooeyn/toucan --limit 5`, then `gh run download <id> -R zooeyn/toucan -n firmware`.
7. Commit and push every keymap or firmware change to `main`. Do not leave the work on a branch. Then reply with that run's link: `https://github.com/zooeyn/toucan/actions/runs/<id>`. The person wants the run in the answer, every time, not only on request.
