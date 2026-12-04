# HVAC Analyzer Mobile releases

This repository distributes public Android APK releases and release metadata; it does not publish the application source. APK downloads are public and can be inspected.

## Current release: 1.17.1 (build 30)

- App: HVAC Analyzer Mobile (`com.hvacmodbus.app`)
- APK: [Download hvac-analyzer-mobile.apk](https://github.com/JosueJosende/hvac-analyzer-mobile-releases/releases/download/v1.17.1/hvac-analyzer-mobile.apk)
- [All releases](https://github.com/JosueJosende/hvac-analyzer-mobile-releases/releases)
- Size: 6,196,108 bytes
- SHA-256: `7dcfeabe0b7e5e4d29a9d35045e9fa0679d3af1fc9251758d3339e5e0d74ef9b`
- Signing certificate SHA-256: `c1f91c52b1b75bd57fa1d7b2619110f78351a9c51a08a3fd35821eee4e698d8f`
- Signature: one RSA-4096 signer, APK Signature Scheme v2; non-debuggable

A feature release: cloud exports are queued on the device when the upload cannot complete and are
sent by hand from Settings, with duplicate warnings and honest status. Automatic upload is disabled in
this version. Existing installations stay activated; connections, alarms, monitoring and formats are
unchanged.

## Activation

A fresh installation needs a ten-character installation code and internet access for its first
activation. Codes are case-insensitive and accept a hyphen between groups of five. Once activated,
the app starts without rechecking the server and works offline. Reinstalling or clearing data can
reactivate with the same code on the same phone. For a code in use on another device or a changed
device identity, contact josuejosende@gmail.com.

## Migration

The release uses the same signing certificate as 1.12.4 through 1.16.0, so an in-place update keeps
local configuration and existing activation. A debug-signed installation cannot be updated with a
release-signed APK: Android rejects mismatched signatures. Do not uninstall without first exporting
and verifying a configuration backup; uninstalling deletes local data.
