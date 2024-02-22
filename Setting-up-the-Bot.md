# Preface

When self hosting the bot, some initial configuration is required. Such as adding users to the `Instructor` whitelist, which allows them to use commands with the bot, or changing settings for how the bot handles attendance. First, make sure you have followed the main [deployment and technical setup](https://github.com/vile/discord-attendance-bot?tab=readme-ov-file#usage) guide. Now that the bot is deployed, online, and in your server, you can start editing the bot's settings.

# Syncing Guild Commands

To make commands accessible, all slash commands need to be synced to the guild. Firstly, make sure the bot has `View Channel` and `Send Message` permissions in the channel you are mentioning it in, you can later revoke these permissions either at the role or channel level. Then, mention the bot followed by the `sync` command  and the `~` operator to sync all guild commands to the current guild. Such as `<@BOT_USER_ID> sync ~` (see [Sync command group](https://github.com/vile/discord-attendance-bot/wiki/Bot-Commands#sync)). This command should only need to be run once. 

# Editing Bot Settings

There are only three main settings that need to be changed on the bot: adding/remove users from the instructor whitelist, changing the attendance rate (the percentage of snapshots a user is required to be present in to be counted as "in attendace"), and the interval (in seconds) that the bot will take snapshots of the member list of the target channel. 

## Adding and Removing Instructors

Instructors are added and removed with the `/instructor add [member]` and `/instructor remove [member]` commands from the [Instructor command group](https://github.com/vile/discord-attendance-bot/wiki/Bot-Commands#instructor). It should be kept in mind that the bot application owner(s) are always counted as instructors, whether or not they are explicitly in the whitelist. If the bot application is [team owned](https://discord.com/developers/docs/topics/teams), all users on the team are counted as owners, and therefore counted as valid instructors. It is possible for instructors to remove themselves as well as other instructors.

## Changing Required Attendance

By default, a user is required to be present in [50% of snapshots](https://github.com/vile/discord-attendance-bot/blob/master/main.py#L43). To view the current required attendance, use the `/settings get attendance` command. To change the current required attendance, use the `/settings set attendance [rate]` command, where `rate` (denoted in decimal format, e.g., 0.5 = 50%) is the percentage of snapshots a user must be present in the counted as "in attendance." See the full [Settings command group](https://github.com/vile/discord-attendance-bot/wiki/Bot-Commands#settings).

## Changing Snapshot Interval

By default, a snapshot is taken [every 3 seconds](https://github.com/vile/discord-attendance-bot/blob/master/main.py#L46). To view the current snapshot interval, use the `/settings get interval` command. To change the current snapshot interval, use the `/settings set interval [interval]` command, where `interval` (denoted in whole seconds) is the amount of time between snapshots. See the full [Settings command group](https://github.com/vile/discord-attendance-bot/wiki/Bot-Commands#settings).

## Changing Auto-Clear

By default, snapshot data is **not** automatically cleared when a new session is started and/or when an attendance report is exported. To view the current auto-clear settings, use the `/settings get auto-clear` command. To change the current auto-clear settings, use the `/settings set auto-clear [on_event] [should_clear]` command, where `on_event` is the "event" where auto-clear can happen, and `should_clear` is whether or not snapshot data should be cleared. See the full [Settings command group](https://github.com/vile/discord-attendance-bot/wiki/Bot-Commands#settings).

## Changing Important Ephemeral Messages

By default, "important" messages (those that might be useful to multiple users) are ephemeral (only viewable by the command executor). To view the current important ephemeral messages setting, use the `/settings get ephemeral` command. To change the current important ephemeral messages setting, use the `/settings set ephemeral [are_ephemeral]`, where `are_ephemeral` is whether or not important messages are ephemeral. See the full [Settings command group](https://github.com/vile/discord-attendance-bot/wiki/Bot-Commands#settings).