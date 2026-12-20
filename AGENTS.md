# How to Build Touch Pointer Handler

HarmonyOS smart watch codelab that tells one-finger taps from two-finger taps with `onTouch` and uses them as a tap-combination lock. The user enters four taps in a touch area; four dots show each entry (① or ②). The combination `[1, 2, 1, 1]` unlocks (green background), a wrong one shows "Wrong Combination" (red) and resets after 1.5 seconds; a Reset button clears the state. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page (`pages/Index`) |
| SDK | HarmonyOS 6.1.0(23), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`onTouch`, `TouchEvent`, `TouchType`) |
| Permissions | None |
| Dependencies | None (no OHPM packages) |
| Tested on | Huawei Watch 5, Huawei Watch Ultimate 2 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Whole app: `TARGET_COMBO`, `MAX_LENGTH`, lock states, touch area, dots, reset |
| `entry/src/main/resources/base/element/string.json` | Title, description, touch area hints, reset label |

## How it works

- States: `locked`, `entering`, `unlocked`, `error`. Taps are ignored in `unlocked` and `error`; the touch area is removed when unlocked.
- Finger count: on `TouchType.Down` the page stores `event.touches.length`; on `TouchType.Up` with one remaining touch (the last finger) it records `min(count, 2)` as one entry. A second finger that lands after the first `Down` is counted because each `Down` updates the count.
- To change the code, edit `TARGET_COMBO` and keep its length equal to `MAX_LENGTH` and to the four dots rendered by `ForEach([0, 1, 2, 3])`.
- Two-finger taps need a real device or the emulator's multi-touch input.

## Build and run

1. Open the repository root in DevEco Studio 6.1.0 or later (API 23 SDK); the first sync runs `ohpm install`.
2. Signing: `build-profile.json5` has no `signingConfigs` block (the product refers to `signingConfig: "default"`), so no signing material is committed. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
