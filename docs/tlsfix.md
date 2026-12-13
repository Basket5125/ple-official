# TLSFix — `net.ple.tlsfix` 0.2.1

**Root:** **required** (root mode only)

Modern HTTPS for the apps **you select**. Their HTTPS connections go through PLE, which opens a fresh TLS 1.2/1.3
connection to the real server and checks its certificate strictly against an up-to-date root CA set. Sites that
refuse TLS 1.0, and certificates from newer root CAs, work again. A bad certificate is never let through.

## Requirements
- **Root mode only**; `ca_trust` and `intercept_all_tls` (PLE asks you to confirm twice: it sees all HTTPS
  traffic of the selected apps).

## Settings
| Key | Meaning |
|---|---|
| `includedApps` | Apps that use TLSFix (picked in the app list). Select **Media server** for streamed video/audio of old apps. |

## Do not select
Apps with their own certificate list or pinning (e.g. Firefox, some banking apps): they fail through PLE.
