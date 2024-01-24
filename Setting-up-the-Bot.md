# Preface

When self hosting the bot, some initial configuration is required. Such as adding users to the `Instructor` whitelist, which allows them to use commands with the bot, or changing settings for how the bot handles attendance. First, make sure you have followed the main [deployment and technical setup](https://github.com/vile/discord-attendance-bot?tab=readme-ov-file#usage) guide. Now that the bot is deployed, online, and in your server, you can start editing the bot's settings.

# Editing Bot Settings

There are only three main settings that need to be changed on the bot: adding/remove users from the instructor whitelist, changing the attendance rate (the percentage of snapshots a user is required to be present in to be counted as "in attendace"), and the interval (in seconds) that the bot will take snapshots of the member list of the target channel. 

## Adding and Removing Instructors

Instructors are added and removed with the `/instructor add [member]` and `/instructor remove [member]` commands from the [Instructor command group](https://github.com/vile/discord-attendance-bot/wiki/Bot-Commands#instructor). It should be kept in mind that the bot application owner(s) are always counted as instructors, whether or not they are explicitly in the whitelist. If the bot application is [team owned](https://discord.com/developers/docs/topics/teams), all users on the team are counted as owners, and therefore counted as valid instructors. It is possible for instructors to remove themselves as well as other instructors.