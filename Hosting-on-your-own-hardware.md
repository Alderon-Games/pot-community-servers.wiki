**BY HOSTING SERVERS YOU AGREE TO OUR SERVER HOSTING AGREEMENT HERE:** https://alderongames.com/legal/server-hosting-agreement

Path of Titans Server Files can be downloaded and updated using a automated command line utility called Alderon Games Cmd. This is similar to SteamCMD.

**AlderonGamesCmd can be downloaded for Windows, Mac, Linux here:**
- [Windows](https://launcher-cdn.alderongames.com/AlderonGamesCmd-Win64.exe)
- [Mac](https://launcher-cdn.alderongames.com/AlderonGamesCmd-Mac)
- [Linux](https://launcher-cdn.alderongames.com/AlderonGamesCmd-Linux)

Please Note that running this executable will not download the server software, you will need to use the below instructions to pass command line arguments to tell it what to download and where.

**Important Note:**
Alderon Games Cmd does not currently update itself, it's recommended you might have to download it when building a container so to ensure it's up to date. We plan on adding this in the future, however it won’t get changed often and old versions should still work. 

# Server Authentication
Both `AlderonGamesCmd` and `PathOfTitansServer` will need user authentication to the Alderon Games Platform, this can be any account that has access to the game. If you want to hive the database of two servers together using `-Database=Remote`, they will need to the same account. These are specified in the examples as a email and password, however you can also optionally specify `-AuthToken=` for `PathOfTitansServer` by using the token generated via this page here after signing in.

Due to Windows having a 1024 character limit on command line argument and it being a Json Web Token which is fairly long, we have added the ability to specify it via Process Environment Variable instead. You can use the environment variable `AG_AUTH_TOKEN` instead.

### [▶ Generate AUTH Token Here ◀](https://alderongames.com/oauth/hosting-token)

Please note that after you click "Generate New Token", the page will not display your same token twice if you leave or refresh the page. This is done for security reasons. If you have lost or forgotten your token, you can generate another one via the page, just make sure you update your server with the new token. When you generate a new token any old tokens will be revoked, which can cause issues if they are still in use.

![](https://cdn.discordapp.com/attachments/193204194117681154/922895541623488522/unknown.png)

# Beta Branch
Right now we recommend using `demo` as the Beta Branch, in some rare cases, you might want to use the other branch `demo-public-test`
Please note that if you want to setup a server on the public test branch you will need to get access to that branch via the public test instructions here: [Public Test Branch Signup Instructions](https://alderongames.com/public-test-branch-desktop)

# Server GUIDs (Globally Unique Identifier)
Each Path of Titans Server will need a unique identifier. If you have trouble generating one, please go here:
https://duckduckgo.com/?q=random+guid&atb=v296-1&ia=answer
This GUID is linked to your Path of Titans server and Alderon Games Account it starts with. Please replace the GUID blank of 
`00000000-0000-0000-0000-000000000000` in the below command line with the one you generated. It is in the format of UUIDv4

# Database
Server can use a Local or Remote Database. Specified using `-Database=Local` or `-Database=Remote`. We recommend using a Local Database unless you plan on connecting shared character data between servers.

# Extra Command Line Arguments
`-MULTIHOME=000.000.000` 
This command will be the address the server will bind to for the network adapter

`-ServerListIP=000.000.000`
 This command will be the address the server will publicly broadcast to. Useful if you want players to connect via a different IP, Firewall, Relay or DDoS protection. If you get timeouts after trying to connect to your server via the server list, but the direct IP connect works, you will need to specify it.

# RCON Extra Command Line Arguments
These Commands will override the equivalent RCON Game.ini commands.  Use case is scenarios where the entity in control of the physical server is assigning specific RCON Ports and IPs to different server instances.  This is to prevent the enduser manager of a server instance from overriding Ports and IPs in Game.ini in a datacenter server.  The Game.ini RconPort= and RconIP= can be edited here: [https://github.com/Alderon-Games/pot-community-servers/wiki/Source-RCON](https://github.com/Alderon-Games/pot-community-servers/wiki/Source-RCON)

`-RconPort=`

and

`-RconIP=`

## RCON Command Line Config Information
- When IP is set to 0.0.0.0 will bind to all local addresses, if you want it to only bind to one adapter please insert that local address there instead.
```7777 = Default Game Port
7778 = Default Query Port + 1
7779 = Default Rcon Port + 2
7780 = Default Stats Port + 3
```

# Windows Server Setup

**Example Command Line: Windows eg Update.bat**
```
SET BETA_BRANCH="demo"
SET AG_SERVER_EMAIL="username@alderongames.com"
SET AG_SERVER_PASS="alderon games password"
SET INSTALL_DIR="C:\Server1\"
AlderonGamesCmd-Win64.exe --game path-of-titans --server true --beta-branch %BETA_BRANCH% --install-dir %INSTALL_DIR% --username %AG_SERVER_EMAIL% --password %AG_SERVER_PASS%
```

**Starting your server after updating: (Windows)**
```
./PathOfTitans/Binaries/Win64/PathOfTitans-Server-Shipping.exe -Port=7777 -BranchKey=demo -log -Username=username@alderongames.com -Password=AlderonPassword -ServerGUID=00000000-0000-0000-0000-000000000000 -Database=Local
```

**Full Example Script with Auto Restart on Crash eg UpdateAndRun.bat**
```
SET BETA_BRANCH="demo"
SET AG_SERVER_EMAIL="username@alderongames.com"
SET AG_SERVER_PASS="password"
SET INSTALL_DIR=C:\Server1
SET SERVER_GUID="00000000-0000-0000-0000-000000000000"
SET DATABASE="Local"
SET PORT=7777

:Run
echo (%time%) Updating Server Files
%INSTALL_DIR%\AlderonGamesCmd-Win64.exe --game path-of-titans --server true --beta-branch %BETA_BRANCH% --install-dir %INSTALL_DIR% --username %AG_SERVER_EMAIL% --password %AG_SERVER_PASS%

echo (%time%) Starting Server
"%INSTALL_DIR%\PathOfTitans\Binaries\Win64\PathOfTitansServer-Win64-Shipping.exe" -log -Port=%PORT% -BranchKey=%BETA_BRANCH% -Username=%AG_SERVER_EMAIL% -Password=%AG_SERVER_PASS% -ServerGUID=%SERVER_GUID% -Database=%DATABASE%

echo (%time%) WARNING: Server Closed or Crashed, Restarting in 60 seconds.

timeout /t 60
goto Run
```

# Linux Server Setup (DOCUMENTATION IS WORK IN PROGRESS)

**Example Command Line: Linux eg Update.sh**
```
export BETA_BRANCH="demo"
export INSTALL_DIR="./"
export AG_SERVER_EMAIL="username@alderongames.com"
export AG_SERVER_PASS="alderon games password"
./AlderonGamesCmd --game path-of-titans --server true --beta-branch $BETA_BRANCH --install-dir ./ --username $AG_SERVER_EMAIL --password $AG_SERVER_PASS
```
