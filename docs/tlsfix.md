# TLSFix — `net.ple.tlsfix`

**Root:** **required**

Modern HTTPS for old apps. There are two versions, and PLE picks the one for your phone.

## 0.3.0: Android 4.1 to 4.4
Replaces the HTTPS part of Android itself. All apps get TLS 1.3 and today's root certificates. PLE **does not see** the
traffic, no apps have to be selected, and no PLE certificate is needed for it.

1. Turn the tweak on.
2. Restart the phone once.

Limits:
- Apps with their own HTTPS code (Firefox, Chrome, some banking apps) keep it.
- Google Play and Google's services keep Android's old HTTPS.
- Streams played by Android's media server are not covered. 0.2.1 did that for the apps you selected.
- Servers that only know SSL 3.0 or RC4 no longer connect.

If Android keeps restarting, it starts without the change by itself. Turning the tweak off puts Android's own files back.

## 0.2.1: other Android versions
The HTTPS connections of the apps **you select** go through PLE, which opens a fresh TLS 1.2 or 1.3 connection to the real
server and checks its certificate. PLE asks you to confirm twice, because it sees all HTTPS traffic of those apps.

| Key | Meaning |
|---|---|
| `includedApps` | Apps that use TLSFix (picked in the app list). Select **Media server** for streamed video and audio of old apps |

Do not select apps with their own certificate list or pinning (Firefox, some banking apps): they fail through PLE.
