# Instant Replay for OBS

Let your viewers replay the moment. When someone types `!replay` in your Twitch or YouTube chat,
the last seconds of your stream play back on screen, straight from OBS's own replay buffer.
`!clip` saves the moment to disk without showing it. Everything runs inside OBS on your PC:
no website, no account, no browser source.

![The Instant Replay dock in OBS](docs/dock.png)

## Features

- `!replay` plays the last 10 to 120 seconds on stream, with an optional fade and slow motion.
- `!clip My title` saves a clip with a title, without showing it.
- Viewer voting (on by default): a replay plays when enough viewers ask for it. A moderator's
  `!replay` approves it straight away.
- Choose who can use each command: everyone, subscribers and members, moderators, or only you.
- Cooldowns per viewer and for everyone, so chat cannot spam replays.
- Twitch and YouTube at the same time. Chat is read only: no logins, no bot account.
- Clips are filed by date: `Videos\Instant Replays\2026-12-01\Replays` and `...\Clips`.
- A setup wizard that does the OBS side for you: replay buffer, replay scene, folders, commands.
- A dock with the chat connections and the replay status, and an on/off switch in the dock,
  in Tools > Instant Replay and as OBS hotkeys.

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
4. Start OBS. The setup wizard opens by itself.

![Windows SmartScreen: More info, then Run anyway](docs/smartscreen.png)

## First setup

The wizard asks for your Twitch channel and YouTube channel (your @handle), how long a replay is,
which scenes show replays, where clips are saved, and who can use each command. You can open it
again any time from **Tools > Instant Replay > Setup...**.

## Commands

| Command | Who (default) | What it does |
|---|---|---|
| `!replay` | Everyone | Starts or joins a vote; plays the replay on stream |
| `!clip` or `!clip My title` | Moderators and you | Saves a clip to disk, not shown on stream; the title is optional |

## Updates

Instant Replay checks for a new version when OBS starts. When one is out, OBS shows
"New update available" with **Update Now**, **Remind me Later** and **Skip Version**.
Update Now downloads the update in the background and installs it when you close OBS
(Windows asks for permission once). It never interrupts a stream, and you can turn the
check off in the setup wizard. See what changed in the [changelog](CHANGELOG.md).

## Privacy

- Chat is read from public Twitch and YouTube chat, read only.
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

- **No replay plays:** check the dock. Instant Replay must be on, chat must say Connected, the
  replay buffer must be on, and the scene you are live on must be ticked in the setup wizard.
  Commands are ignored until the setup wizard is finished.
- **YouTube says "Waiting":** it connects by itself when your stream starts.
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
