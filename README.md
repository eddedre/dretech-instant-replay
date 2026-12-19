# Instant Replay for OBS

Let your viewers replay the moment. When someone types `!replay` in your Twitch chat, the last
seconds of your stream play back on screen. Everything runs inside OBS on your PC: no website, no
account, no browser source.

## Features

- `!replay` plays the last 5 to 120 seconds on stream (30 by default).
- Choose who can use the command: everyone, subscribers, moderators, or only you.
- Cooldowns per viewer and for everyone, so chat cannot spam replays.
- Twitch chat, read only: no logins, no bot account.
- Clips are written to your Videos folder, `Videos\Instant Replays`, one folder per day, and stay
  there. You can point the plugin at another folder, a NAS included.
- An update check when OBS starts, with a pop-up offering the new version.

## Requirements

- Windows 10 or 11, 64-bit
- OBS Studio 33 or newer

## Install

1. Download the latest `dretech-instant-replay-...-setup.exe` from
   [Releases](https://github.com/eddedre/dretech-instant-replay/releases/latest).
2. Close OBS and run the installer.
3. Windows may say "Windows protected your PC" because the installer is not code signed.
   Click **More info**, then **Run anyway**. Updates installed from inside OBS do not show this;
   it appears only for an installer you download in your browser.
4. Start OBS.

![Windows SmartScreen: More info, then Run anyway](docs/smartscreen.png)

## First setup

In OBS, open **Tools > Instant Replay Setup...**. Set your Twitch channel, who can use the command,
the replay length, the clip folder and the cooldowns, tick the scenes you want replays over, press
**Build replay scene**, then **Save**. Save applies right away, no OBS restart, and **Test replay**
posts one test command so you can see it work.

You can also set everything by hand: create a scene named `Instant Replay` with one Media Source in
it named `Instant Replay Media`, add that scene as a hidden Scene item in every scene you want
replays over, and write your Twitch channel into `settings.json`, in
`%APPDATA%\obs-studio\plugin_config\dretech-instant-replay\settings.json`:

```json
{ "twitch_channel": "yourchannel" }
```

Every other key is optional; the defaults are documented in the repository's setup guide. Keys the
setup window does not own are read once at OBS start, so edit those with OBS closed and restart OBS
to pick up a change.

Then start streaming or recording. The plugin records the replay itself and starts when you do.

## Commands

| Command | Who (default) | What it does |
|---|---|---|
| `!replay` | Everyone | Plays the last few seconds on stream |

## Updates

Instant Replay checks for a new version when OBS starts. When one is out, OBS shows
"New update available" with **Update Now**, **Remind me Later** and **Skip Version**.
Update Now downloads the update in the background and installs it when you close OBS
(Windows asks for permission once). It never interrupts a stream, and you can turn the
check off in `settings.json`. See what changed in the [changelog](CHANGELOG.md).

## Privacy

- Chat is read from public Twitch chat, read only.
- The update check downloads two small files from this GitHub page. It sends no account, ID or
  settings; like any web request, GitHub sees your IP address.
- Clips never leave your PC.

## Uninstall

Close OBS, then open Windows Settings, go to Apps, find **Instant Replay** in the list and
choose Uninstall. If OBS is still open, the uninstaller asks you to close it first. Your clips
stay where they are.

If you uninstalled version 0.1.3 or earlier while OBS was open, the plugin can still load
without an entry in Apps. Close OBS and delete the folder
`C:\ProgramData\obs-studio\plugins\dretech-instant-replay\` to finish removing it.

## Troubleshooting

- **No replay plays:** check that you are streaming or recording, that the hidden `Instant Replay`
  item is in the scene you are live on (Tools > Instant Replay Setup... builds it), and that your
  Twitch channel is set.
- **More detail:** start OBS with `--verbose` (add it to the OBS shortcut's Target), then
  Help > Log Files > View Current Log has a line for every command it ignored and why.

## License and source code

Instant Replay is free software under the GNU General Public License v2.0 (see [LICENSE](LICENSE)).
It includes code from OBS Studio and from multi-chat. This page holds the installers only. Under
GPLv2 section 3(b), the complete corresponding source code for any release is available on request,
for no more than the cost of providing it, for at least three years after the last release. Email
the contact below, name the release (for example `v0.1.2`) and put the tag in the subject.

## Contact

brian@dre-tech.co