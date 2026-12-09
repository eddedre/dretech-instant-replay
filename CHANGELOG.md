# Changelog

All notable changes to this project are documented in this file.

## [0.1.4] - 2026-12-08

A small fix for removing the plugin.

- Uninstalling while OBS is open now asks you to close OBS first. Before, it left the plugin file behind while reporting success, and OBS kept loading the plugin. If that happened to you, close OBS and delete `C:\ProgramData\obs-studio\plugins\dretech-instant-replay\`.

## [0.1.3] - 2026-12-07

A small update, mostly for streamers who record to a network drive.

- Clips filed within the same drive or network share are renamed in place instead of copied again, so filing a clip no longer reads and writes the whole file once more over the network while you stream.
- The installer's last page shows the standard message again.

## [0.1.2] - 2026-11-30

First public release of Instant Replay for OBS Studio, for Twitch and YouTube streamers.

### What you get

- `!replay` plays the last seconds of your stream straight from OBS's replay buffer, on stream, then files the clip to your own PC.
- Viewer voting, on by default: a replay plays when enough viewers ask inside the window (2 to 5 votes, 10 to 30 seconds). Turn voting off and the first eligible `!replay` plays at once.
- A moderator's or the streamer's own `!replay` skips the vote and plays at once; while a vote is open, their `!replay` approves it and the vote's clip plays early.
- `!clip` saves the same moment silently to the Clips folder, with an optional title that only moderators and the streamer can set.
- Twitch and YouTube chat at the same time, read only, no logins.
- A setup wizard (connect your chats, set the buffer, scene and folder, who can use each command, test it) and a status dock with an on/off switch in the dock, Tools menu and on OBS hotkeys.
- Clips on a network share are kept waiting when the share drops and filed, oldest first, when it is back.
- An in-app update check when OBS starts, offering updates that are signed by the owner; the update installs when you close OBS.

### Requirements

- Windows 10 or 11, 64-bit
- OBS Studio 33 or newer, 64-bit

### Known limits

- The installer is not code signed. Windows SmartScreen asks you to click More info, then Run anyway, when you download it in a browser.
- Only OBS 33 has been tested live, on one machine.
- Long runs: a 4 hour real-time run with live Twitch and YouTube chat and a 1 hour run with an OBS recording going (NVENC, 720p30) were clean. Streaming output, heavier encoder settings, a full 8 hour run and closing OBS with a vote open have not been tested.
- Filing to a network folder is not flushed to disk with fsync, so a power cut at the wrong instant can lose the newest journal entry.
