# Changelog

All notable changes to this project are documented in this file.

## [0.2.0] - 2026-12-19

The lean build. A rewrite around one command. Everything the plugin did besides `!replay` is gone, and the replay
now comes from a buffer the plugin owns instead of OBS's.

### Removed

- The status dock, the old Tools menu entry and the three OBS hotkeys.
- The old setup wizard. The plugin no longer edits your OBS profile or starts OBS's replay buffer.
- YouTube chat. Twitch only.
- Viewer voting. A moderator's or the streamer's `!replay` no longer "approves" anything; everyone
  follows the `replay_who` access level.
- Clip filing, the network-share journal (`pending-moves.json`), and the `!clip` command.
- The `SetEnabled` and `GetEnabled` obs-websocket requests. `enabled` is edited in the setup window
  or in `settings.json` now.
- The speed, slow motion, volume, fade, `buffer_length_s` and `auto_start_buffer` settings. The two
  old keys that have a new name are carried over instead of dropped: `replay_length_s` becomes
  `buffer_s` and `base_folder` becomes `clip_dir`, but only for a file that has no `buffer_s` yet.

### Changed

- Replays come from the plugin's own replay buffer, not OBS's. The plugin never starts, stops or
  reads OBS's replay buffer, so OBS's Replay Buffer setting no longer matters. The buffer runs while
  you are streaming or recording, or for the whole session with `capture_mode: always`.
- Clips stay where the plugin writes them, in `clip_dir` (default: your Videos folder plus
  `Instant Replays`), as `<clip_dir>\YYYY-MM-DD\Replays\HH-mm-ss_replay_twitch_<viewer>.mp4`. The
  folder you set is used exactly as set, a NAS share or a folder that does not exist yet included, so
  only a relative path falls back to the default, with one warning. Nothing deletes or moves them, so
  they accumulate until you clean the folder.
- The clip folder is checked before each save, on a helper thread and within 3 seconds: reachability
  only, no test file and nothing at capture start. When it cannot be reached, that replay is refused
  (silent to viewers, one debug line per refusal and one warning per outage in the OBS log) and
  capture keeps running instead of switching off. A `clip_dir` on a drive letter that does not exist
  now refuses every replay with that warning; before, the save failed and OBS stopped its buffer.
- Stopping your stream or recording while a clip is still being written no longer freezes OBS or
  switches replays off for the rest of the session: the plugin waits for the write, and capture comes
  back by itself once it ends. At OBS exit it waits at most 5 more seconds and then leaves the output
  to OBS.
- The replay is not seeked or trimmed: the saved clip starts at the first keyframe inside the
  `buffer_s` window.
- The update pop-up is kept, and is never shown while you are streaming or recording.

### Added

- A setup window under Tools > Instant Replay Setup...: your Twitch channel, who can use `!replay`,
  the replay length, the clip folder and both cooldowns in one small window, with a **Build replay
  scene** button that creates the `Instant Replay` scene and its media source when missing and adds
  the scene as a hidden item to the scenes you tick, and a **Test replay** button. The entry exists
  even when the plugin is switched off.
- Live apply: Save writes the seven settings the window owns into `settings.json` (every other key
  is kept) and applies them at once, no OBS restart. A changed replay length or clip folder restarts
  the replay recorder after any replay in flight ends; switching the plugin off does too.
- A dormant start: with `enabled: false` at OBS start the plugin now waits quietly instead of doing
  nothing at all, so the window can switch it on live.
- New settings keys in `settings.json`: `capture_mode` (`live` or `always`), `buffer_s` (5 to 120,
  default 30), `clip_dir`, `video_encoder` (`auto`, `x264` or `nvenc`), `capture_bitrate_kbps`,
  `capture_height`, `capture_fps_divisor`, `capture_audio_track`, and `max_play_s`.
- `docs/lean-setup.md`: the clean install, every settings key, the upgrade path from 0.1.x, and what
  each warning line in the OBS log means.

### Fixed

- A Twitch channel of 3 letters, such as `xqc`, is now accepted. The old rule asked for at least 4
  and turned real 3-letter channels away, in both `settings.json` and the setup window. The rule
  is now 3 to 25 letters, digits or underscores.
- Control characters in a hand-edited `clip_dir` or `base_folder` no longer garble the log lines
  that name the folder; they are shown as `?`.
- A settings key of the wrong JSON type (`buffer_s` or `replay_length_s` as a string, `clip_dir` or
  `base_folder` as a number) now counts as absent: the defaults and the 0.1.x carry-over apply
  instead of reading garbage.

### Upgrading from 0.1.x

Your existing `settings.json` is read as is. Keys this build does not know are ignored, and keys it
does not have simply stop doing anything. Two exceptions: for a file that has no `buffer_s` yet, the
old `replay_length_s` becomes `buffer_s` and the old `base_folder` becomes `clip_dir`, in memory at
start, with the file left untouched. A carried `base_folder` receives the clips directly now instead
of being a background copy target; if that folder is on a network share that is down, the replay is
refused (see the clip folder check above) instead of being filed later. Press Save in the setup window with any change to end the
carry-over for good. The old `pending-moves.json` and any half-filed clips are left where they are.
The volume 0.1.x wrote to the media source stays, and the private fade transitions it put on each
replay item stay; `docs/lean-setup.md` says how to remove them. Slow motion is forced back to 100
percent on the first replay after the upgrade.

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
