# FoodTicketCard

SportWatch food card demo. A phone app sends a list of single-use payment codes (SUKs) over Wear Engine; the watch stores them and uses the next one for a payment by NFC card emulation (HCE), or as a QR code with the code as text and a 20 second countdown. A "no suk left" page appears when the list is used up. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.1.1(19) target, 4.0.0(10) compatible (`build-profile.json5`) |
| System modules | `@system.wearengine` (through the bundled SDK), `@ohos.nfc.cardEmulation`, `@system.file`, `@system.storage`, `@system.brightness`, `@system.vibrator`, `@ohos.router` |
| Permissions | `ohos.permission.NFC_CARD_EMULATION` |
| Tested on | SportWatch devices listed in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/js/MainAbility/pages/index/index.js` | P2P receiver, SUK import, choice of NFC or QR |
| `entry/src/main/js/MainAbility/pages/nfcPayment/nfcPayment.js` | Takes the next SUK and starts HCE |
| `entry/src/main/js/MainAbility/pages/QRPayment/qrPayment.js` | QR code, code text and countdown |
| `entry/src/main/js/MainAbility/pages/noSuk/` | Shown when no SUK is left |
| `entry/src/main/js/MainAbility/util/dataStore.js` | SUK list and cursor: `saveSuksArray`, `numberOfSuks`, `consumeNextSuk` |
| `entry/src/main/js/MainAbility/util/hce.js` | HCE service, payment AIDs, APDU answer |
| `entry/src/main/js/MainAbility/util/keyStore.js` | `@system.storage` wrapper |
| `entry/src/main/js/MainAbility/constants/constants.js` | Watch package, phone package and phone fingerprint |
| `entry/src/main/js/MainAbility/wearenginesdk/wearengine.js` | Vendored Huawei Wear Engine SDK 5.0.2.306 (Apache-2.0); do not edit |
| `entry/src/main/config.json` | Page list, NFC permission and the `HOST_APDU_SERVICE` skill HCE needs |

## Before it runs

- Fill `PHONE_APP_PACKAGE_NAME` and `PHONE_APP_FINGERPRINT` in `constants/constants.js`: both are empty.
- If you change the bundle name, also change it in the `hce.stop` and `hce.start` calls in `util/hce.js`.
- A companion phone app is required and is not in this repo. Without it there are no SUKs, and both payment buttons lead to the "no suk" page.
- NFC payment needs a physical SportWatch with NFC and an HCE reader that selects one of the AIDs in `util/hce.js`.

## SUK data

- The phone sends a JSON array, as a message or a text file. The first item must have `sukId` or `code`; the QR page shows `code`.
- The array is stored in `internal://app/suks.json`; `suksCursor` in `@system.storage` points to the next unused item. A new import replaces the list and resets the cursor.
- `consumeNextSuk` moves the cursor before the payment happens, so opening a payment page already uses up a SUK. `peekNextSuk` reads without using it.
- The HCE answer in `util/hce.js` is a fixed byte sequence ending in `90 00`; no real payment is made.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator or a physical watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch). Use a physical watch for NFC and Wear Engine.

## Conventions

- Lite JS only: no `@kit.*` imports and no ArkUI components. Pages use `@system.*`, `@ohos.router` and `@ohos.nfc.cardEmulation`.
- Every page must be listed in `module.js[].pages` of `config.json`; the route is that exact string, including case.
- All SUK access goes through `util/dataStore.js`.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
