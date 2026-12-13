# WhatsApp 2.11 Revival — `net.ple.whatsapp` 0.1.56

**Root:** **required** (root mode only)

Revives the original **WhatsApp 2.11.234 (2014)** (version code 48446 only), Android 2.3–4.4.

## How
PLE runs WhatsappLegacy's engine (packed in the tweak, unmodified) as a **linked device** of your account and
answers the old app on `e1`–`e16.whatsapp.net` locally.

## Setup
1. Set `cc` (country calling code) and `phone` (your number) in the settings.
2. Turn the tweak on. A notification shows a pairing code.
3. On your main phone: WhatsApp → Linked devices → Link with phone number, enter the code.

## What works
Chats, groups, photos, voice notes, videos, history.

## Requirements and limits
- **Root mode only** (`root`, `iptables_redirect`), ARMv7 phones.
- Your main phone stays the primary device. Calls are not supported.
