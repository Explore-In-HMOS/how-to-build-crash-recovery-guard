# How To Build Crash Recovery Guard

HarmonyOS smart watch codelab for fault-aware recovery: `appRecovery` is enabled in the `AbilityStage`, the recoverable `EntryAbility` saves a small checkpoint in `onSaveState` and restores it on an `APP_RECOVERY` launch, an `errorManager` `ErrorObserver` catches a deliberate JS error and requests a guarded `appRecovery.restartApp()`, and a `LoopObserver` reports a deliberate 800 ms main-thread stall. Every step lands in a persisted incident timeline (last 8 events). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `NavDestination` builders |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Ability Kit (`appRecovery`, `errorManager`, `AbilityStage`), ArkData (`preferences`), Basic Services Kit, Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Module config | `srcEntry` of the module is `./ets/abilitystage/AppAbilityStage.ets`; `EntryAbility` has `"recoverable": true` |
| Bundle name | `com.hmosdemos.wearable.how_to_build_crash_recovery_guard` |
| Tested on | Huawei Watch 5 |
| Tests | Template Hypium tests only (`entry/src/test/`, `entry/src/ohosTest/`) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/abilitystage/AppAbilityStage.ets` | `enableAppRecovery(ALWAYS_RESTART, SAVE_WHEN_ERROR, SAVE_WITH_FILE)` |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Detects `LaunchReason.APP_RECOVERY`, restores the checkpoint, logs a launch incident, `onSaveState` writes the checkpoint to `wantParam` |
| `entry/src/main/ets/services/RecoveryGuardService.ets` | Error observer on/off (persisted), JS error trigger, 60 s restart cooldown, `saveAppState`, `restartApp`, LoopObserver (200 ms threshold) and the stall demo |
| `entry/src/main/ets/services/IncidentTimelineStore.ets` | Timeline persisted in preferences `crash_recovery_guard_timeline`, capped at `MAX_EVENTS = 8` |
| `entry/src/main/ets/models/` | `RecoveryCheckpoint` (serialize/restore), `IncidentEvent`, `LaunchRecoveryState` |
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host |
| `entry/src/main/ets/pages/guide/` | `GuideHomePage`, `CrashRecoveryPage` (change state, observer toggle, JS error), `FreezeGuardPage` (simulate loop timeout), `TimelinePage` (reset demo); `PageRoutes`, `RouteBuilders`, `AppNavigator` |

## How recovery works

- A new `UIAbility` only takes part in recovery with `"recoverable": true` in `module.json5`, because recovery is enabled for the whole app in the stage.
- Platform recovery and the error observer are separate: with the observer off, a JS error still goes through `appRecovery`; with it on, the observer saves state and calls `restartApp()`.
- `restartApp()` is limited to once per minute; the service stores the last restart time in preferences `crash_recovery_guard_state` and logs a cooldown event instead of restarting.
- The stall demo is a busy-wait on the main thread on purpose; the LoopObserver callback may not fire on the emulator.
- The error is thrown from `setTimeout` so it escapes the click handler and reaches the observer.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator; launch from the device, not the debugger, to see real recovery restarts. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep the deliberate crash and stall triggers bounded and behind explicit buttons.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
