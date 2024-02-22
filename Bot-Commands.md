All commands are restricted to users in the `Instructor` whitelist or the active bot owner(s). 

# Attendance

Starting an attedance session is only supported in normal [voice channels](https://discordpy.readthedocs.io/en/stable/api.html?highlight=discord%20channel#discord.VoiceChannel), other channel type such as Stages are not supported. The bot **must** have the `View Channel` permission for the target channel, whether that be through an explicit permission (channel override or role), or inhereited (such as through the @everyone role).

| Command | Description                                                  | Usage                         |
| ------- | ------------------------------------------------------------ | ----------------------------- |
| start   | Start an attendance session                                  | /attendance start \[channel\] |
| stop    | Stop the active attendance session                           | /attendance stop              |
| stats   | Get stats for the active attendance session                  | /attendance stats             |
| get     | Get an attendance report for the last active session         | /attendance get               |
| clear   | Permanently delete all activity from the last active session | /attendance clear             |

# Instructor

The bot application owner(s) are always counted as instructors, whether or not they are explicitly in the whitelist. If the bot application is [team owned](https://discord.com/developers/docs/topics/teams), all users on the team are counted as owners, and therefore counted as valid instructors. It is possible for instructors to remove themselves as well as other instructors.

| Command | Description                                                 | Usage                         |
| ------- | ----------------------------------------------------------- | ----------------------------- |
| add     | Add a user to the instructor whitelist                      | /instructor add \[member\]    |
| remove  | Remove an existing instructor from the instructor whitelist | /instructor remove \[member\] |
| show    | Show the current list of users on the instructor whitelist  | /instructor show              |

# Settings

By default, the minimum attendance rate (percentage) is [50%](https://github.com/vile/discord-attendance-bot/blob/master/main.py#L43) and the snapshot interval is [3 seconds](https://github.com/vile/discord-attendance-bot/blob/master/main.py#L46).

## Get

| Command    | Description                                                           | Usage                    |
|------------|-----------------------------------------------------------------------|--------------------------|
| attendance | Get the current minimum attendance rate                               | /settings get attendance |
| interval   | Get the current snapshot interval                                     | /settings get interval   |
| auto-clear | Get the current auto clear settings                                   | /settings get auto-clear |
| ephemeral  | Get whether or not important attendance commands are ephemeral or not | /settings get ephemeral  |

## Set

| Command    | Description                                                           | Usage                                              |
|------------|-----------------------------------------------------------------------|----------------------------------------------------|
| attendance | Set the minimum attendance rate                                       | /settings set attendance [rate]                    |
| interval   | Set the snapshot interval                                             | /settings set interval [interval]                  |
| auto-clear | Enable or disable snapshot auto clear for a specific event            | /settings set auto-clear [on_event] [should_clear] |
| ephemeral  | Set whether or not important attendnace commanda are ephemeral or not | /settings set ephemeral [are_ephemeral]            |


# Dev

The `sync` command is required to show application commands in the guild. This is a text-based command (non-slash command), and is triggered by mentioning the bot (`<@BOT_USER_ID>`). See [command body](https://about.abstractumbra.dev/discord.py/2023/01/29/sync-command-example.html#command-body) ([archive](https://archive.ph/vsSFz)) for usage operators.



| Command | Description                         | Usage                                       |
| ------- | ----------------------------------- | ------------------------------------------- |
| sync    | Sync commands to the current guild  | `<@BOT_USER_ID>` sync [None/~/*/^/GUILD_ID] |
| reload  | Hot reload a specific extension/cog | `<@BOT_USER_ID>` reload [cog]               |