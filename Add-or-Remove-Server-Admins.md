<a href="https://imgbb.com/"><img src="https://i.ibb.co/XFwwWJs/image-5.png" alt="image-5" border="0" width="100%"></a>
> [!CAUTION]
> We have moved our documentation to a new location! Please visit [Server Admin](https://hosting.pathoftitans.wiki/guide/server-admins#server-admin) for the most up-to-date information for this page.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/XFwwWJs/image-5.png" alt="image-5" border="0" width="100%"></a>

### How to setup admins on your community server!
You can add admins to your server two ways, either by turning off your server and editing the Game.ini file, or by logging into your server and using some chat commands. If you plan on bulk adding many users, we suggest editing your Game.ini file.

# Add Admins to Game.ini
Important Note: The server must be stopped / restarted for these changes to take effect.

You must edit `Game.ini` to add Server Admins

Path:
`/Config/WindowsServer/Game.ini`

Underneath the `[/Script/PathOfTitans.IGameSession]` header, enter the Alderon Games ID (AGID) of your admins, one player per line. You can add additional lines to enable more then one admin at once. To remove an admin, simply remove the line with their AGID.

TIP: You can use in-line comments (using a semicolon) to add notes about admins for better organization.

## Example Game.ini
```
[/Script/PathOfTitans.IGameSession]
ServerAdmins=048-236-424
;Best friends with KangarooBoing88
ServerAdmins=123-456-789
ServerAdmins=543-226-532
```

# Add with Chat Command
You can also add and remove server admins via the in-game chat commands "Promote" or "Demote". This can be used while your server is running. [More information here.](https://github.com/Alderon-Games/pot-community-servers/wiki/Admin-Chat-Commands#admin-tools)

`/promote <user> <adminrole>` 
> Example: `/promote Jiggy dinomaster` <br>
> Promotes the player to the specified admin role.<br>
> `+Permission=promote` 

`/demote <user>` 
> Example: `/demote Jiggy` <br>
> Removes all admin roles of that player.<br>
> `+Permission=promote` 

If you want to create different admin roles, see this article: [Add or Remove Player Roles](https://github.com/Alderon-Games/pot-community-servers/wiki/Add-or-Remove-Player-Roles)