# WhatsApp Revival — `net.ple.whatsapp` 0.2.1

**Root:** **required** (root mode only)

Revives the original **WhatsApp 2.11.234 (2014)** (version code 48446) and **WhatsApp 2.12.146 (2015)**
(version code 450522), Android 4.0–4.4.

## How
PLE runs WhatsappLegacy's engine (packed in the tweak, unmodified) as a **linked device** of your account and
answers the old app on `e1`–`e16.whatsapp.net` locally.

## Setup
1. Set `cc` (country calling code) and `phone` (your number) in the settings.
2. Turn the tweak on. A notification shows a pairing code.
3. On your main phone: WhatsApp → Linked devices → Link with phone number, enter the code.

## What works
- Chats, groups, photos, voice notes, videos, history.
- Stickers, shown as pictures.
- Mentions, shown as names. To mention someone, type `@` and their contact name or phone number.
- One to one voice calls, in 2.12.146 only.
- Call log in 2.12.146, with incoming calls that were missed or answered on another device.

## Requirements and limits
- **Root mode only** (`root`, `iptables_redirect`), ARMv7 phones.
- Your main phone stays the primary device.
- Video calls and group calls are not supported. WhatsApp 2.11.234 has no calls.
- Calls made from your main phone do not appear in the call log. A call answered there shows a length of 1 second.
- The ringing tone also plays when the other phone is off or offline.
- From older history only the newest stickers become pictures. The rest stay as `[Sticker]`.
