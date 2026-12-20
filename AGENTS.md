# Lifeline

Smart wearable (HarmonyOS watch) emergency app that watches the heart rate sensor and places a call to a stored emergency contact when the rate stays outside 40 to 140 BPM for 10 seconds. One scrolling page shows the live BPM (colored by range), a status line and buttons to start and stop monitoring, set the emergency contact (name and number typed into a dialog) and test the call. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`) with an `ArcButton` and a `CustomDialog` |
| SDK | HarmonyOS 5.1.0(18) compatible (`build-profile.json5`, no target set) |
| Bundle | `com.hmosdemos.wearable.lifeline` |
| Kits | Sensor Service Kit (`sensor.on(HEART_RATE)`), Telephony (`@ohos.telephony.call` `makeCall`), Contacts Kit, ArkUI, Ability Kit; Call Service Kit and ArkData `relationalStore` are imported only by unused helpers |
| Permissions | `ohos.permission.READ_HEALTH_DATA`, `ohos.permission.READ_CONTACTS` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Whole app: UI, heart rate subscription, threshold check (`LOW_THRESHOLD`, `HIGH_THRESHOLD`, `ABNORMAL_DURATION`), `triggerEmergencyCall` |
| `entry/src/main/ets/pages/ContactDialog.ets` | `AddContactDialog`: name and phone text fields |
| `entry/src/main/ets/utils/PermissionsUtil.ets` | `requestPermissionsFromUser` wrapper |
| `entry/src/main/ets/utils/ContactUtils.ets` | Contacts Kit add/update/delete/query helpers; only `getContacts` is imported, by the unused `pickContact` |
| `entry/src/main/ets/model/TypeUtils.ets` | `DefaultCallData` (VoIP call model), not used |
| `entry/src/main/resources/base/element/string.json` | All UI and status strings |

## How monitoring works

- Start requests `READ_HEALTH_DATA`, then subscribes to `sensor.SensorId.HEART_RATE` every 2 s; each reading runs `checkHeartRateAbnormalities`.
- The first out-of-range reading stores `abnormalStartTime`; if it is still out of range 10 s later, `call.makeCall(contactNumber)` runs and the timer resets. Any in-range reading resets it.
- The emergency contact lives only in page state (`contactNumber`); `saveEmergencyContact` is a stub, so it is lost when the app closes.
- `sensor.off` is guarded by `sensorId`, which is never assigned, so Stop does not unsubscribe the sensor. Use `sensor.off(sensor.SensorId.HEART_RATE)` when fixing it.

## Before it runs

- Heart rate needs a real watch worn on the wrist; the emulator has no heart rate sensor.
- `makeCall` needs a watch with calling (eSIM or a paired phone).

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use automatic signing or a manual profile with the watch UDID.
3. Build: `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- UI text goes in `string.json`, not literals (the dialog still has literals).
- Always unsubscribe sensors when monitoring stops or the page disappears.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
