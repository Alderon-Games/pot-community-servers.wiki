## Important Note: The server must be stopped / restarted for these changes to take effect.

1. Select "Files" from the Tools panel:

![](https://cdn.discordapp.com/attachments/405326713602572293/843780410236600320/unknown.png)

2. Enter the Config folder. If this folder does not exist, create a folder called `Config` by clicking "Options > Create folder" at the top right.
3. Enter the WindowsServer folder. If this folder does not exist, create a folder called `WindowsServer` by clicking "Options > Create folder" at the top right.
4. Inside the WindowsServer folder, edit the Game.ini file. If this file does not exist, create a file called `Game.ini` by clicking "Options > Create file"
5. Underneath the `[ServerWebhooks]` header, create an entries for each of the webhooks eg `PlayerReport="https://discord-webhook-url-here/"`

Path:
`/Config/WindowsServer/Game.ini`

## Example Game.ini
```
[ServerWebhooks]
; Set this to true if you want the server to call webhooks
bEnabled=false
; Discord or General
; Discord will format the messsage for posting directly to the channel
; General will format the message to be consumed by your own website / server / backend
Format="Discord"
PlayerReport="https://discord-webhook-url-here/"
PlayerLogin=""
PlayerLogout=""
PlayerKilled=""
PlayerQuestComplete=""
PlayerQuestFailed=""
PlayerRespawn=""
PlayerWaystone=""
ServerRestart=""
AdminSpectate=""
AdminCommand=""
```

## Creating Discord Webhooks

You can create a Discord webhook for your Discord channel by following these steps:
1. Go into your desired channel settings and select "Integrations"
2. Create a new webhook.
3. Copy the webhook URL and paste it into your Game.ini file.

![](https://cdn.discordapp.com/attachments/193204194117681154/845301124818272286/unknown.png)

## Webhook List

#### PlayerReport


- PlayerLogin

- PlayerLogout

- PlayerKilled

- PlayerQuestComplete

- PlayerQuestFailed

- PlayerRespawn

- PlayerWaystone

- ServerRestart=

- AdminSpectate

- AdminCommand