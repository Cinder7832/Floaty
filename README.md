# Floaty

Floaty is a Dynamic Island for Windows 11: a small pill at the top centre of
your screen that reshapes itself for what is going on, such as music, a volume
change or a timer, and opens into pages for your files, clipboard, search,
reminders and more. It is one small exe with nothing
to install.

## Download

**[Download Floaty.exe](https://github.com/Cinder7832/Floaty/releases/latest/download/Floaty.exe)**
for Windows 11 on Intel and AMD PCs. There is no version for ARM PCs
(Snapdragon) yet.

Put the exe somewhere it can stay, such as a `Floaty` folder in your
Documents, then double-click it. Point at the island to open it.

Floaty starts with Windows from then on. To stop that, switch off **Start with
Windows** in Settings > Behaviour. If you move the exe later, switch it on
again there.

Older versions and what changed in each are on the
[Releases page](https://github.com/Cinder7832/Floaty/releases).

### "Windows protected your PC"

The first time you run Floaty, Windows will probably show a blue box saying
it protected your PC. This is because the app is not code-signed yet, so
Windows has no publisher name to show and warns about it as it does for any
unsigned download. It is not a sign that something was found in the file.

To run it, choose **More info**, then **Run anyway**.

If you want to check the file first, each release has a `SHA256SUMS` file.
In PowerShell, `Get-FileHash Floaty.exe` should print the same value.

On PCs with Smart App Control turned on, Windows may block unsigned apps
with no option to run them. Floaty cannot work around that.

## Using it

| Do this | To |
| --- | --- |
| Point at the island | Expand it |
| Click the island | Expand it straight away |
| Click the icons beside the open island | Switch between pages, such as Now playing, Today, Clock, Shelf and Search |
| Drag the float, or press along the water | Go to that point in the track |
| Click the gear at the top right of any page | Open Settings |
| Click the tray icon | Open the island, or close it |
| Drag files onto the island | Keep them on the Shelf |
| Hold Alt and drag the island | Move it anywhere, on any display |
| Press Ctrl+Alt+H, in any app | Hide the island, or show it again |
| Right-click something on a page, such as a copied item or a file | Open a menu of what can be done with it |
| Right-click the island anywhere else, or the tray icon | Open Floaty's menu |

What it shows:

- **Now playing.** Music or video from any app, with artwork, synced lyrics for
  music apps, and the song as water with a float you can drag.
- **Today.** The time, this month's calendar and the weather, with reminders you
  type as you would say them ("call mum at 6pm"). Paste a private calendar link
  to see events from Google Calendar, Outlook or Todoist.
- **Clock.** Up to three timers at once, a stopwatch with laps, and up to three
  alarms. Alarms and reminders ring only while Floaty is running and the PC is
  awake; any you miss are shown afterwards.
- **Shelf.** Drop files on the island and drag them out again later. Convert
  pictures, sound, video and PDFs without uploading them.
- **Clipboard.** The last 50 things you copied, to find, pin and paste.
- **Search.** Apps, files, Windows settings and what Floaty holds, from one
  field, even with a typo.
- **Shortcuts.** Up to 12 apps, files, folders or web pages as tiles, with a tab
  for up to ten of your own wallpapers.
- **Notes.** Short notes, kept in a plain text file.
- **Devices.** What is connected to your PC, Bluetooth battery levels, and how
  long each app has been in front.
- **Stats.** Processor, memory, network, disk and graphics figures. It starts
  empty: choose what it shows in Settings > Features.
- **Volume and brightness.** Sliders beside the open island, with a list under
  each for the volume of each app and the brightness of every monitor that
  allows it.
- **Notices.** Charging, low battery, Caps Lock, drives, a lost connection, and
  the microphone or camera in use. Click the microphone to mute it.

Floaty only takes keyboard focus when you ask it to, stays out of Alt-Tab, and lets clicks
beside the pill through to the window underneath.

## Settings

Click the gear on any page, or right-click the island and choose **Settings**.
You can change what the island shows at rest, its colours, how see-through it
is, its font, size, shape and position, what happens when an app is full
screen, which features and notices are on, and whether Floaty starts with
Windows. Changes apply straight away.

The island's colours are yours to pick, and a colour you pick is drawn
exactly as you picked it. Under Look, Background and Accent come first and
**More colours** has seven more: text, secondary text, text on accent,
warning, liquid, surfaces and outline. Each is worked out for you until you
pick one. Where a colour you picked would be hard to read, Settings says so
and offers a readable shade; it does not change the colour by itself. The
text stays the same whatever is behind a see-through island, and the island
is shaded a little behind it instead. Both can be changed under More colours.

Settings are kept in a plain text file, `%APPDATA%\Floaty\config.toml`,
which you can also edit by hand. Every setting is explained in the file.

## What goes online

Besides looking for updates, three things use the internet to begin with, and
each has a switch under Settings > Features:

- **Weather** asks Open-Meteo (`open-meteo.com`) for the forecast where your PC
  is, to about ten kilometres, if Windows lets Floaty know that. Type a city to
  use that instead.
- **Synced lyrics** sends the title, artist, album and length of each song a
  music app plays to LRCLIB (`lrclib.net`).
- **Search** has a last row that opens your browser on Google with what you
  typed, only when you choose that row.

**Calendar links** is off until you switch it on. It then fetches your calendar
from Google, Microsoft or Todoist, using the private link you paste.

With no internet Floaty shows the last weather and calendar events it had, with
their age, and asks again when the connection is back. To do that after a
restart it keeps them on your PC, encrypted by Windows for your account, and
deletes them when you switch the feature off.

## Updates

Floaty checks for a new version shortly after it starts and then once a day.
When there is one it tells you, and the menu and the Settings page get an
update button. Nothing is downloaded or installed until you click it.

- **What is contacted for updates:** GitHub only. Floaty asks `github.com` for one
  small file from this repository's latest release, and GitHub hands it
  over from its download servers (`githubusercontent.com`). It also
  fetches `links.json` from this repository, the list of links under
  **Links** in Settings > About. Floaty sends
  nothing about you or your PC and uses no cookies. GitHub sees your IP
  address, as it would if you opened this page.
- **How an update is checked:** every update is signed. Floaty only accepts
  one whose signature matches the key built into the copy you are running,
  and whose size and SHA-256 match what was signed.
- **Turning it off:** turn off **Check for updates automatically** under About in
  Settings, or set `check = false` under `[updates]` in the settings file. You can still
  use **Check now** whenever you like.

Updating replaces the exe in place and restarts Floaty. Your settings are
kept.

## Uninstalling

1. Turn off **Start with Windows**, which is on unless you changed it (in
   Settings > Behaviour or the tray icon's right-click menu).
2. Right-click the tray icon and choose **Quit Floaty**.
3. Delete the exe.
4. Delete the folders `%APPDATA%\Floaty`, with your settings, and
   `%LOCALAPPDATA%\Floaty`, with your screen time, calendar links, the last
   weather and events, what you pinned on the Clipboard page, and your timers,
   Shelf and unfinished notes.

Floaty puts nothing anywhere else.

## Something wrong?

Open an issue on the
[Issues page](https://github.com/Cinder7832/Floaty/issues). It helps to say
what you did, what you expected, what happened instead, your Floaty version
(Settings > About) and your Windows version (Settings > System > About).

## Licences

© 2027 Devanand Asai. All rights reserved.

Floaty is free to use, at home and at work. It is not open source, and this
repository does not hold its source code. The full terms are in
[LICENSE.txt](LICENSE.txt). To share Floaty, please share a link to this page
instead of a copy of the file.

Floaty includes icons from
[Lucide](https://lucide.dev) and open-source Rust libraries; their licences
are in `THIRD-PARTY-LICENSES.txt`, which is also attached to every release.
