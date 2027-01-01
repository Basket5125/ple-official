# WhatsApp Revival — `net.ple.whatsapp` 0.5.0

**Root:** **required** (root mode only)

Revives the original **WhatsApp 2.11.234 (2014)** (version code 48446) and **WhatsApp 2.12.146 (2015)**
(version code 450522), Android 4.0–4.4.

## How
PLE runs its own engine (packed in the tweak) as a **linked device** of your account and answers the old app on
`e1`–`e16.whatsapp.net` locally. The engine is free software (GPL-3):
[source](https://github.com/Basket5125/ProjectLegacy/tree/main/tweaks/whatsapp/engine).

## Setup
1. Set `cc` (country calling code) and `phone` (your number) in the settings.
2. Turn the tweak on. A notification shows a pairing code.
3. On your main phone: WhatsApp → Linked devices → Link with phone number, enter the code.

## What works
- Chats, groups, photos, voice notes, videos, history.
- Stickers, shown as pictures.
- **Synchronize now** in the settings fetches the latest messages of your 40 newest chats from the main phone again.
- Mentions, shown as names. To mention someone, type `@` and their contact name or phone number.

In 2.12.146 only:
- One to one voice and **video calls**.
- **Blue ticks**, in both directions. In a group they turn blue when everyone has read the message. Your WhatsApp privacy setting for read receipts applies.
- **Last seen** and online, for people who share it.
- **Message info**: when a message was delivered and read, and by whom.
- **Typing…** in both directions.
- Call log, with incoming calls that were missed or answered on another device.

## Updating from 0.2.1
The phone should stay linked. If a notification shows a new pairing code, link it again as in the setup.

## Requirements and limits
- **Root mode only** (`root`, `iptables_redirect`), ARMv7 phones.
- Your main phone stays the primary device.
- Group calls are not supported. WhatsApp 2.11.234 has no calls; it shows delivery ticks, outside groups only.
- Messages that arrived before the update to 0.4.0 send no read receipt when you open them.
- Calls made from your main phone do not appear in the call log. A call answered there shows a length of 1 second.
- The ringing tone also plays when the other phone is off or offline.
- From older history only the newest stickers become pictures. The rest stay as `[Sticker]`.
