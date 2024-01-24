## Preface

When self hosting the bot, some initial configuration is required. Such as adding users to the `Instructor` whitelist, which allows them to use commands with the bot, or changing settings for how the bot handles attendance. First, make sure you have followed the main [deployment and technical setup](https://github.com/vile/discord-attendance-bot?tab=readme-ov-file#usage) guide. Now that the bot is deployed, online, and in your server, you can start editing the bot's settings.

## Editing Bot Settings

There are only three main settings that need to be changed on the bot: adding/remove users from the instructor whitelist, changing the attendance rate (the percentage of snapshots a user is required to be present in to be counted as "in attendace"), and the interval (in seconds) that the bot will take snapshots of the member list of the target channel. 

TODO