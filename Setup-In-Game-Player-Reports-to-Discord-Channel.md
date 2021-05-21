## Important Note: The server must be stopped / restarted for these changes to take effect.

1. Select "Files" from the Tools panel:

![](https://cdn.discordapp.com/attachments/405326713602572293/843780410236600320/unknown.png)

2. Enter the Config folder. If this folder does not exist, create a folder called `Config` by clicking "Options > Create folder" at the top right.
3. Enter the WindowsServer folder. If this folder does not exist, create a folder called `WindowsServer` by clicking "Options > Create folder" at the top right.
4. Inside the WindowsServer folder, edit the Game.ini file. If this file does not exist, create a file called `Game.ini` by clicking "Options > Create file"
5. Underneath the `[/Script/PathOfTitans.IGameSession]` header, create an entry `ReportPlayerWebhook="https://discord-webhook-url-here/"`

Path:
`/Config/WindowsServer/Game.ini`

## Example Game.ini
```
[/Script/PathOfTitans.IGameSession]
ReportPlayerWebhook="https://discord-webhook-url-here/"
```

## Creating Discord Webhooks

You can create a Discord webhook for your Discord channel by following these steps:
1. Go into your desired channel settings and selecting "Integrations"
2. Create a new webhook.
3. Copy the webhook URL and paste it into your Game.ini file.

![](https://cdn.discordapp.com/attachments/193204194117681154/845301124818272286/unknown.png)