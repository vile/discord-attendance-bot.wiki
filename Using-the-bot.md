# Preface

This section is meant to be followed after the bot has been [deployed](https://github.com/vile/discord-attendance-bot?tab=readme-ov-file#usage) and [configured](https://github.com/vile/discord-attendance-bot/wiki/Setting-up-the-Bot).

# Taking Attendance

All commands referenced can be found in the [Attendance command group](https://github.com/vile/discord-attendance-bot/wiki/Bot-Commands#attendance).

## Starting and Stopping a Session

To start an attendance session, any instructor must be present in the target voice channel (and for the entire duration of the session), then use the `/attendance start [channel]` command. The bot will then respond, confirming that the session is active and snapshots are actively being taken; the bot will also have a dynamicly updating status indicating that a session is active ("Watching x students"). The session will end on one of two conditions, either an instructor using the `/attendance stop` command, or there not being an instructor in the voice channel when a snapshot is taken.

## Generating a Report

To generate a simple report output (after a session has ended with at least one snapshot), use the `/attendance get` command.

### Export to CSV

Optionally, attendance output can be exported to CSV either as a direct Discord file upload, or as a password-protected cloud upload. When using `/attendance get` two, single-use, buttons ("Generate CSV" and "Upload to Mystbin (CSV)") will temporarily be available to all instructors. To export to CSV, click one (or both) buttons.

## Clearing Attendance

Before starting a new attendance session, clear the existing snapshot data using the `/attendance clear` command. Snapshot/attendance data is also cleared every time the bot starts. Automatic clearing of snapshot data and be configured to reduce attendance friction (see [Settings command group](https://github.com/vile/discord-attendance-bot/wiki/Bot-Commands#settings)).