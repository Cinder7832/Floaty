# Floaty

Floaty is a Dynamic Island for Windows 11: a small pill at the top centre of
your screen that shows the time and reshapes itself for what is going on,
such as music, a volume change or a timer. It is one small exe with nothing
to install.

## Download

The first version is not out yet. These links start working when it is.

| Your PC | Download |
| --- | --- |
| Most PCs (Intel or AMD) | [floaty-x64.exe](https://github.com/Cinder7832/Floaty/releases/latest/download/floaty-x64.exe) |
| ARM PCs (Snapdragon) | [floaty-arm64.exe](https://github.com/Cinder7832/Floaty/releases/latest/download/floaty-arm64.exe) |

Not sure which? Open Settings > System > About and look at "System type".

Put the exe somewhere it can stay, such as a `Floaty` folder in your
Documents, then double-click it. Floaty needs Windows 11.

Older versions and what changed in each are on the
[Releases page](https://github.com/Cinder7832/Floaty/releases).

### "Windows protected your PC"

The first time you run Floaty, Windows will probably show a blue box saying
it protected your PC. This is because the app is not code-signed yet, so
Windows has no publisher name to show and warns about it as it does for any
unsigned download. It is not a sign that something was found in the file.

To run it, choose **More info**, then **Run anyway**.

If you want to check the file first, each release has a `SHA256SUMS` file.
In PowerShell, `Get-FileHash floaty-x64.exe` should print the same value.

On PCs with Smart App Control turned on, Windows may block unsigned apps
with no option to run them. Floaty cannot work around that.

## Using it

| Do this | To |
| --- | --- |
| Point at the island | Expand it |
| Click the island | Expand it straight away |
| Click the icons beside the open island | Switch between Now playing and Today |
| Drag the float, or press along the water | Go to that point in the track |
| Click the tray icon | Open Settings |
| Right-click something on a page, such as a copied item or a file | Open a menu of what can be done with it |
| Right-click the island anywhere else, or the tray icon | Open Floaty's menu |

What it shows:

- **Now playing.** Music or video from any app, with artwork, the song as
  water with a float where you are, and
  previous, play and next.
- **Volume and brightness.** Changing either fills the island to that level.
  While the island is open, an upright slider for each sits beside it.
  Click the speaker to mute. The round button under each opens a list: the
  volume of each app, or the brightness of every monitor, which can be
  linked to move together.
- **Status notices.** Charger connected, battery low, Caps Lock, a new audio
  device, microphone or camera in use. A small droplet stays beside the
  island for as long as the microphone or camera is in use.
- **Timer and stopwatch**, on a page of their own. Set any time on the
  wheels, or time something and mark laps. A finished timer
  stays until you press Stop or +1 min.
- **Today.** The time with its seconds, the date and this month's calendar.
- **Wallpapers**, on a tab of the Shortcuts page. Up to ten of your own
  pictures, each a click away. Nothing is downloaded.

Floaty only takes keyboard focus when you ask it to, stays out of Alt-Tab, and lets clicks
beside the pill through to the window underneath.

## Settings

Click the tray icon, or right-click the island and choose **Settings**.
You can change the background (glass, blurred wallpaper or solid), how
see-through it is, motion, which display it sits on, what happens when an
app is full screen, which notices appear, and whether Floaty starts with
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

1. If you turned on **Start with Windows**, turn it off first (in Settings
   or the right-click menu).
2. Right-click the tray icon and choose **Quit Floaty**.
3. Delete the exe.
4. Delete the folders `%APPDATA%\Floaty`, with your settings, and
   `%LOCALAPPDATA%\Floaty`, with your screen time, calendar links and the last
   weather and events.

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
