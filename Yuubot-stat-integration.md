# Introduction

Yuubot is a discord bot available only on the KC-kaga discord.

## Why use YuuBot?

* live crash notification

* live status updates (sorties ran, total expedition sent and return, and many more!)

## Prerequisite
It is necessary to join the KC-KAGA discord in order to use this feature. You can join it [here](https://discord.gg/2tt5Der), or click on the `Report script status via Discord` text under the `Preferences` Tab on KAGA.

## Commands

You can use commands to communicate with Yuubot. They are:

| Commands | Function |
|--------- | ---------|
| \!kaga -k,--key |  Yuubot tells you your secret key. |
| \!kaga -s,--status |  Yuubot tells you your current status. Use only at `#stat-spam` |

## Instructions

1. Join the discord.

2. Enter `!kaga -k` or `!kaga --key` on the `#general` tab. Yuubot would PM you your API-KEY. Likewise, you could message her directly the `!kaga -k` command.

   You will receive a reply from YuuBot containing your API-KEY.

   ![Yuu Get API KEY](https://i.imgur.com/q2k5dgD.png?raw=true)

3. Under Kaga's preference tab, enter your API-KEY. The validity of your key is determined by the border colour of the box you entered the key in. Remember to save after updating the API-key.

   If your API-key is valid, the border of the box will turn green.

   ![Valid API KEY](https://i.imgur.com/l5akYqO.png?raw=true)

   If not, it will remain red.

   ![Invalid API KEY](https://i.imgur.com/oDjxnyo.png?raw=true)

4. On the `#stat-spam` channel, you can check your status via the `!kaga -s` or `!kaga --status` command. The border colour indicates your script status.

   Green would mean the script is running

   ![Script Online](https://i.imgur.com/E31E49r.png?raw=true)

   Red would mean that KAGA is offline and no script is running.

   ![Script Offline](https://i.imgur.com/rn948g3.png?raw=true)
