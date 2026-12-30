<p align="center"><img src="docs/images/cover.png" alt="Halo: a quiet clock for your charging hours" width="100%"></p>

# Halo

*A quiet clock for your charging hours.*

Halo turns your Android phone into a calm bedside or desk display, in the spirit of iOS StandBy. Plug the phone in,
turn it sideways, and a full-screen calendar or clock fades in. Turn it upright or unplug it and it goes away.

<table>
  <tr>
    <td><img src="docs/images/style-calendar.png" alt="Halo calendar style" width="560"></td>
    <td><img src="docs/images/app-home.png" alt="Halo app home screen" width="200"></td>
  </tr>
</table>

## Highlights

- **Seven styles**, swipe sideways on the clock to change: Calendar, Analog, Lines, Digital, Float, Agenda, Dial.
- **Colour themes**: seven for the classic styles and six for the Dial, each previewed live in the app.
- **Wake on charge**: opens by itself when the phone is charging and turned sideways.
- **Quick Settings tile** for a phone on a stand with no charger: opens when the phone is sideways, ends when it isn't.
- **Works over the lock screen** and wakes the display.
- **Auto night**: glides into the red Night theme when the room gets dark.
- **Stays out of the way**: waits until the phone is still, steps aside for phone calls and Android Auto, and can
  stay off while USB debugging is on or while you are using the phone.
- **Halo for Mac**: the Dial as a Mac screen saver, with a small app to pick its colour (see below).
- **OLED friendly**: the picture drifts imperceptibly slowly so no pixel stays lit in the same spot for hours.

## The styles

| Calendar | Analog |
| --- | --- |
| ![Calendar](docs/images/style-calendar.png) | ![Analog](docs/images/style-analog.png) |
| **Lines** | **Digital** |
| ![Lines](docs/images/style-lines.png) | ![Digital](docs/images/style-digital.jpg) |
| **Float** | **Agenda** |
| ![Float](docs/images/style-float.png) | ![Agenda](docs/images/style-agenda.png) |
| **Dial** | |
| ![Dial](docs/images/style-dial.png) | |

- **Calendar**: Monday-first month grid with today circled, a large serif date behind it, the month and the time on
  one line (aligned with the first and last weekday letters).
- **Analog**: a stretched face with thin spokes, a ring of short ticks that lights up with the seconds, thick rounded
  hands and a second hand that glides smoothly.
- **Lines**: the Analog face's ring of short ticks (lighting up with the seconds) around a big digital time, with the
  date above it.
- **Digital**: the time as large as the screen allows (sized to fill the width), on a soft gradient.
- **Float**: chunky rounded digits that overlap, slightly tilted, with no colon. Themes that would look the same in
  Float (Dark, Ocean, Steel) are skipped when you swipe through colours there.
- **Dial**: a round face after the Bauhaus Clock look: raised silver chips with a glowing strip every 5 minutes, fine minute ticks, small minute numerals turned to follow the rim, wide hour numerals, slim silver hands and a hair-thin second hand. The glow colour follows the theme.
- **Agenda**: a compact analog clock on the left, today's events on the right under a "TODAY" heading with the date (timed events only, up to four, from the phone's
  calendars). Halo asks for read-only calendar access only when you pick Agenda. The events also show on the lock
  screen, so anyone who sees the phone sees today's event titles. The in-app preview uses sample events.

## Alarm screen

When an alarm rings in **Expressive Clock**, Halo opens over everything, even on the lock screen and even when the phone is
not charging or sideways. It shows the Lines digital clock on the left and big **Dismiss** and **Snooze** buttons on the right
(the Agenda layout). The buttons press the clock app's own Snooze and Dismiss, so the snooze length is that app's setting.
It is optional: turn on **Notification access** for Halo (More settings > Permissions). Halo only looks at alarm
notifications, and stores and sends nothing.

Limit: **Samsung Clock** does not work, because Samsung draws its own alarm card and exposes no Snooze or Dismiss buttons to other apps.

## Colours

**Classic, Forest, Night, Steel, Mist, Ocean and Dark** work with every style. **Navy, Meadow, Chalk and Court** were
made for the Dial and are offered only there; the Dial in turn offers just **Dark, Navy, Night, Meadow, Chalk and
Court**. Dark is pure black, Chalk is a light, off-white version of it, and Night is the dim red one that Auto night
glides into.

| Classic | Forest | Night | Ocean |
| --- | --- | --- | --- |
| ![Classic](docs/images/theme-classic.png) | ![Forest](docs/images/theme-forest.png) | ![Night](docs/images/theme-night.png) | ![Ocean](docs/images/theme-ocean.png) |

The Dial's colours:

| Navy | Meadow | Chalk |
| --- | --- | --- |
| ![Navy](docs/images/dial-navy.png) | ![Meadow](docs/images/dial-meadow.png) | ![Chalk](docs/images/dial-chalk.png) |
| **Court** | **Dark** | **Night** |
| ![Court](docs/images/dial-court.png) | ![Dark](docs/images/dial-dark.png) | ![Night](docs/images/dial-night.png) |

## Halo for Mac

The Dial also comes as a Mac screen saver. The **Halo** app installs it and lets you pick the colour from fourteen
dials (seven dark, seven light); the choice shows on the screen saver within a minute.

1. Download `Halo-Mac-1.0.dmg` from the [GitHub release](../../releases/latest), open it and drag **Halo** to Applications.
2. Open Halo (it is not notarized, so the first time use right-click > Open), pick a colour. It installs the screen saver for you.
3. In System Settings, choose **Halo** under Screen Saver.

Apple silicon Macs only, macOS 13 or newer. The source is in [`macos-screensaver/`](macos-screensaver/); `./build.sh`
builds `build/Halo.app` with the Command Line Tools (no Xcode needed).

## Install

The signed release build is in [`release/Halo-1.1.apk`](release/Halo-1.1.apk) (about 1.2 MB), also attached to the
[GitHub release](../../releases/latest).

1. Copy it to the phone and open it, or `adb install release/Halo-1.1.apk`.
2. Open Halo and allow **Display over other apps** (the home screen shows an Allow button until you do). Halo needs it
   to open itself.
3. Switch **Wake on charge** on.
4. For the stand mode, add the **Halo** tile to Quick Settings (swipe down twice, tap the pencil, drag Halo in).

Notes:

- Halo runs a small background service so it can watch for charging and orientation. Android requires that service to
  have a notification. Halo never asks for the notification permission, so on Android 13 and newer that notification stays
  hidden and everything works normally. (The optional **Notification access** for the alarm screen is a different permission.)
- On Samsung phones, set Halo's battery usage to **Unrestricted** if it ever stops opening.
- The release APK is signed with a different key from debug builds, so it cannot be installed over a debug build.
  Uninstall the debug build first (this resets Halo's settings and permission).

## Build from source

Requirements: JDK 17, the Android SDK (platform 34, build-tools 35), and a phone or emulator for testing.

```bash
git clone https://github.com/thepracticalobserver/halo.git && cd halo
echo "sdk.dir=/path/to/your/Android/sdk" > local.properties
export JAVA_HOME=$(/usr/libexec/java_home -v 17)     # macOS; on Linux point it at a JDK 17
./gradlew assembleDebug                              # app/build/outputs/apk/debug/app-debug.apk
```

A release build needs the signing key, which is **not** in this repository. See
[`docs/NEW-DEVICE.md`](docs/NEW-DEVICE.md) for how to restore it (or what happens if you make a new one).

## Documentation

| File | What it is |
| --- | --- |
| [`CLAUDE.md`](CLAUDE.md) | The brief for a new Claude Code session: rules, commands, behaviour, gotchas, how we work |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | How the app is put together, file by file, with the reasoning behind each decision |
| [`docs/NEW-DEVICE.md`](docs/NEW-DEVICE.md) | Checklist for continuing on a new computer, phone or Claude session |
| [`scripts/capture-screenshots.sh`](scripts/capture-screenshots.sh) | Regenerates the screenshots in `docs/images/` from a connected phone |

## Credits and licences

- Calendar design inspired by **Duo Calendar** by Radoslav Bali. Clock faces inspired by **iOS StandBy**.
- The "Halo" wordmark and the large calendar date are set in **Playfair Display**, under the SIL Open Font License 1.1
  ([`licenses/PlayfairDisplay-OFL.txt`](licenses/PlayfairDisplay-OFL.txt)). The Dial's numerals are set in **Michroma**, also SIL OFL 1.1
  ([`licenses/Michroma-OFL.txt`](licenses/Michroma-OFL.txt)). The Dial is inspired by Bauhaus Clock and is not affiliated with it.
- Built with Jetpack Compose and the Android Car App library (used only to detect Android Auto).

© 2026 James Joice. All rights reserved. See [`LICENSE`](LICENSE): the code may be read, but not copied, modified or redistributed.
