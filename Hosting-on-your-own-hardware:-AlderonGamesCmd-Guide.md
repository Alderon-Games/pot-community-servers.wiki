Path of Titans Server Files can be downloaded and updated using a automated command line utility called Alderon Games Cmd. This is similar to SteamCMD.

**AlderonGamesCmd can be downloaded for Windows, Mac, Linux here:**
- Windows: <INSERT LINK>
- Mac: <INSERT LINK>
- Linux: <INSERT LINK>

**Important Note:**
Alderon Games Cmd does not currently update itself, it's recommended you might have to download it when building a container so to ensure it's up to date. We plan on adding this in the future, however it won’t get changed often and old versions should still work. 

**Example Command Line: Windows eg Update.bat**
```
SET BETA_BRANCH="demo"
SET AG_SERVER_EMAIL="username@alderongames.com"
SET AG_SERVER_PASS="alderon games password"
SET INSTALL_DIR="C:\Server1\"
AlderonGamesCmd-Win64.exe --game path-of-titans --server true --beta-branch %BETA_BRANCH% --install-dir %INSTALL_DIR% --username %AG_SERVER_EMAIL% --password %AG_SERVER_PASS%
```

**Example Command Line: Linux eg Update.sh**
```
export BETA_BRANCH="demo"
export INSTALL_DIR="./"
export AG_SERVER_EMAIL="username@alderongames.com"
export AG_SERVER_PASS="alderon games password"
./AlderonGamesCmd --game path-of-titans --server true --beta-branch $BETA_BRANCH --install-dir ./ --username $AG_SERVER_EMAIL --password $AG_SERVER_PASS
```