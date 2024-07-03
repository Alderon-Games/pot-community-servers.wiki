<a href="https://imgbb.com/"><img src="https://i.ibb.co/XFwwWJs/image-5.png" alt="image-5" border="0" width="100%"></a>
> [!CAUTION]
> We have moved our documentation to a new location! Please visit [In-Game Player Reports](https://hosting.pathoftitans.wiki/guide/game-report) for the most up-to-date information for this page.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/XFwwWJs/image-5.png" alt="image-5" border="0" width="100%"></a>

If your community server has a big Discord community, it may be useful to have player reports sent directly to your Discord server. This way you can have moderators or admins easily access all reports at a glance.

## Editing the Game.ini
**Important Note:** The server must be stopped while editing server files. You must save your edits and restart your server for any edits to take effect.

To setup In-Game Player reports, you must edit the `Game.ini` file.

Path: `Config/WindowsServer/Game.ini`

Underneath the `[ServerWebhooks]` header, create an entry `PlayerReport="https://discord-webhook-url-here/"`

## Example Game.ini
```
[ServerWebhooks]
bEnabled=true
Format="Discord"
PlayerReport="https://discord-webhook-url-here/"
```

## Creating Discord Webhooks

You can create a Discord webhook for your Discord channel by following these steps:
1. Go into your desired channel settings and select "Integrations"
2. Create a new webhook.
3. Copy the webhook URL and paste it into your Game.ini file.

![](https://cdn.discordapp.com/attachments/193204194117681154/845301124818272286/unknown.png)

## In-Game Player Reports

When on a community server, player reports will not be sent to Alderon Games, and will instead be sent to the community server admins. When in-game, players can press the "P" button to bring up the Player Report feature. They can choose the report type and enter more information about their report. We suggest you encourage your players to use the in-game report feature, as it will automatically grab important information like Alderon Game IDs and map locations.

![](https://dinosaur-web-space.sfo2.cdn.digitaloceanspaces.com/BlogImages/CheaterExampleUI.jpg)