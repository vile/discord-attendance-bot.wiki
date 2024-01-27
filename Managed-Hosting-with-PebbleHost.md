# Preface

[PebbleHost](https://pebblehost.com) is a simple managed hosting solution that allows, among many things, hosting of Discord bots for as little as USD$3 per month. Myself nor this repo are sponsored or affiliated with PebbleHost, I just like them as a simple hosting solution; no affiliate links are used in this wiki.

# Hosting

## Purchase Hosting & Create Account

Navigate to PebbleHost's [Discord Bot Hosting](https://pebblehost.com/bot-hosting) page, and click "Order." Configure your order to your liking, and make sure to choose "Python" under "Bot Language." Next, fill out your account and billing details. Once you have paid your account invoice, you will be emailed a set of credentials for your hosting panel.

## Git Management

PebbleHost allows for the automatic downloading and updating of bot files through Git/GitHub. Once on your hosting panel, navigate to "Git Management" under the "Advanced" tab on the side bar. Put this repo's URL (`https://github.com/vile/discord-attendance-bot`) and the branch (`master`) into the Git Management settings, then click "Save."

<details>
<summary>PebbleHost Git Management</summary>
<br>

[![x-pebblehost-git-management.jpg](https://i.postimg.cc/tTTL21CV/x-pebblehost-git-management.jpg)](https://postimg.cc/xkwxd1m0)

</details>

## Renaming and Editing .env

You need to start the bot once for PebbleHost to pull the files from GitHub, click "Restart" near the top right of your panel. Your bot should fail to start. Now that we have the files for the bot, navigate to the "File Manager," find the `.env.example` file and rename it to `.env`. Then, click on the file to edit it, and input your bot's token (after `DISCORD_BOT_TOKEN=`) and target guild id (after `GUILD_ID=`). Then save the file.

## Change Python Version and Bot File

While still in the "File Manager," find the `pebble-python-config.json` file and click on it to edit it. Change the `main` value to `main.py` and `pythonVersion` to `3.10`. Then save the file.

<details>
<summary>Pebble Python Config JSON</summary>
<br>

[![x-pebblehost-pebble-config.jpg](https://i.postimg.cc/c4SNNLFP/x-pebblehost-pebble-config.jpg)](https://postimg.cc/yWvGms4T)

</details>

## Start the Bot

Now that you have properly configured your PebbleHost panel, click on "Restart" a final time to start your bot. Navigate to your panel's console, where you should see it checking for updates on GitHub, downloading required packages, and finally bringing the bot online.

<details>
<summary>Console Output Example</summary>
<br>

[![x-pebblehost-starting-console.jpg](https://i.postimg.cc/CMCQkH46/x-pebblehost-starting-console.jpg)](https://postimg.cc/xqC5SmhK)

</details>