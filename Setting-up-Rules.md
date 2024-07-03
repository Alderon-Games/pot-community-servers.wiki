<a href="https://imgbb.com/"><img src="https://i.ibb.co/XFwwWJs/image-5.png" alt="image-5" border="0" width="100%"></a>
> [!CAUTION]
> We have moved our documentation to a new location! Please visit [Setting Up Server Rules](https://hosting.pathoftitans.wiki/setup/server-rules) for the most up-to-date information for this page.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/XFwwWJs/image-5.png" alt="image-5" border="0" width="100%"></a>

Setting up Rules is useful for letting your players know the rules for your server. The rules popup will appear the first time a player logs into your server. They must click the "I Accept" button in order to continue playing on your server, otherwise they will be disconnected. Players can also use the `/rules` chat command in-game to read your rules if they need to remind themselves.

**Important Note:** The server must be stopped while editing server files. You must save your edits and restart your server for any edits to take effect.

1. In the Saved folder you must create a file called `Rules.txt`
2. Enter the Rules for your server in the text file and click "Save".

Path: `Saved/Rules.txt`

## Formatting:
You can use text formatting to make your MOTD look nicer or better organize your messages. Formatting cannot be combined (example, `<title><red>This is my title!</></>` will only use the title format). We currently do not support Markdown or HTML in the Rules, we only support the formatting as described below.

You must close formatting with `</>`

`<title>` - Largest title font size.

`<large>` - Large font size.

`<small>` - Small font size.

`<red>` - Use red text colour.

`<orange>` - Use orange text colour.

`<yellow>` - Use yellow text colour.

`<green>` - Use green text colour.

`<blue>` - Use blue text colour.

`<purple>` - Use purple text colour.

`<white>` - Use white text colour.

## Example Rules.txt
```
<title>Jiggy Server Rules</>
<red>1 - Please only attack Camptos.</>
Camptosauruses are very evil!

<orange>2 - Corpse Cove is closed due to dirty water.</>

These are the only rules on this server!
<large>Thanks, and have fun!</>
```
![](https://dinosaur-web-space.sfo2.cdn.digitaloceanspaces.com/BlogImages/RulesExample.JPG)