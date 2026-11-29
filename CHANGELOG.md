# Changelog

## 1.1.0

### CHANGED
- Requires BlinkReceipt 1.77.x: the package depends on `blinkreceipt-ios` with `upToNextMinor(from: "1.77.0")` and the framework declares `BlinkReceiptMinVersion` 1.77.0, so it can be used next to BlinkEngage 1.15. Apps on BlinkReceipt 1.76.x stay on 1.0.0.
- Built from the account linking sources of BlinkReceipt 1.77.0 (WindfallCore `648eba27`, tag `BR-v1.77.0`). The only account linking code change since 1.0.0 is the background refresh fix below.
- Ships AccountLinking 3.1.33 (1.0.0 shipped 3.1.32): background collection in hosts without UIScene support, no sign-in with stored credentials in the background (the action ends as authentication failure 1010 and the account is marked for re-authentication), bundled retailer scripts refreshed to the 2026.10.4 over-the-air set.

### FIXED
- Background refresh keeps its task alive until the refresh finishes (WindfallCore #412, PUR-2514). Before, iOS could end the task about 40 ms after launch while orders were still being grabbed, so the app lost its background time.

## 1.0.0

### ADDED
- First release. Account linking only: `BRAccountLinkingManager`, `BRAccountLinkingConnection`, `BRAccountLinkingConfiguration`, `BRAccountLinkingConnectionIdentifier` and `BRDigitalManager`, without the e-receipt part of BlinkEReceipt and without its Google Sign-In, MSAL and MailCore dependencies.
- Built from the account linking sources of BlinkReceipt 1.76.1, the same account linking code as BlinkEReceipt 2.61.0 (including the re-verify flow for connections that lost their session, `BRAccountLinkingErrorReVerifyRequired`), with the unreachable push notification handler removed from `BRDigitalManager`.
- Includes the background refresh fix from BlinkReceipt master (WindfallCore #406): a background session that ends with any terminal error now completes the background task instead of running into the 25 s watchdog, which iOS counted against future refreshes (Costco and Target background sessions were the visible case).
- Requires BlinkReceipt 1.76.x: the package depends on `blinkreceipt-ios` with `upToNextMinor(from: "1.76.0")`, so a newer BlinkReceipt minor line comes with a new package release. Ships AccountLinking 3.1.32.
