# TouchWiz Debloat — `net.ple.touchwiz` 0.1.0

**Root:** **required** · Samsung phones, Android 4.1 to 4.4

Makes TouchWiz lighter. Nothing is deleted: turning the tweak off brings everything back.

## What it does
- **Turns off apps nobody needs any more:** services that closed (ChatON, S Voice, Samsung Hub, Game Hub and others),
  system updates, KNOX, partner apps and tutorials.
- **Stops the task monitor.** It counts the running apps all the time. On a Galaxy S4 it took about 7 % of a processor
  core without a pause. The task manager still opens, but its widget on the home screen no longer counts.
- **Home button without a delay.** TouchWiz waits 0.3 seconds for a second press, which opens S Voice.
- **Shorter animations.**
- **Wakes the phone less often.** Apps that wake it every few minutes wait for each other, up to five minutes. Alarm
  clocks, reminders and messages keep their exact time.

## How to use it
1. Turn the tweak on.
2. Restart the phone once. Only the last point above needs it.

## Settings
| Key | Default | Meaning |
|---|---|---|
| `closed` | on | Apps whose service has closed |
| `updates` | on | Samsung's system updates |
| `knox` | on | KNOX. Turn this off if a company manages the phone |
| `adverts` | on | Partner apps and tutorials |
| `sharing` | off | AllShare Cast and nearby devices |
| `gestures` | off | Air gesture, Glance view, suggestions |
| `cloud` | off | Samsung Cloud and push messages. Leave this off if contacts sync with your Samsung account |
| `monitor` | on | Stop the task monitor |
| `home` | on | Home button without a delay |
| `animations` | Twice as fast | Or none, or as they are |
| `alarms` | on | Wake the phone less often |
| `keep` | empty | Package names of apps to leave alone |

## Is an app missing?
Apps that you opened in the last days, and apps with a widget on your home screen, are left alone. To get another one back, turn it on
in Android's settings (Application manager, Turned off). PLE then leaves it on. `http://touchwiz.ple.test` lists what is off.

## Limits
- Tested on a Galaxy S4 with Android 4.4.2. The shared wake-ups were tested on Android 4.1 and 4.4, but not yet on a
  Samsung phone after a restart. If Android cannot start with them, it starts without them by itself.
- On Android 4.1 the Home button and the animations stay as they are.
