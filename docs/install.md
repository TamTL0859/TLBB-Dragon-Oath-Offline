# Install, update, move, uninstall

[Back to the start page](../README.md)


## What you need

| | |
|---|---|
| System | Windows 10 or newer |
| Docker Desktop | Install it first and start it once ([docker.com](https://www.docker.com/products/docker-desktop/)) |
| Download | 4 GB in three parts |
| Free space | 9 GB for the game, plus 4 GB for the unzipped download |

## Install

1. Start Docker Desktop.
2. Download all three `TLBB-Setup-part` zips and unzip them into **one** folder.
3. Run `Setup.exe` and choose where to install. The game goes into a new folder `TLBB-Offline` there.
4. Start the game with the **TLBB Offline** shortcut on your desktop and press **Play**.

The first start takes a little longer, because the server is set up. Setup needs administrator rights.

Your antivirus may flag `Game.exe`. Setup doesn't change your antivirus settings. Setup also adds two firewall rules, so `Game.exe` can only talk to your own PC.

## Accounts

| Username | Password |
|---|---|
| `test`, `test2`, `test3`, `test4`, `test5` | `test` |

To make your own account, press **Account** in the launcher, or **Register** in the game.

- Name: 3 to 16 small letters and digits, starting with a letter
- Password: 6 to 32 characters, no spaces
- All characters of one account share the same bank

## Update

1. Close the game and the launcher (also its small icon next to the clock).
2. Unzip the new version and run its `Setup.exe`.
3. It suggests the folder your game is in. Press **Update**.

Your characters are kept. Graphics and sound settings go back to the defaults. Coming from V1.0.7 or older, check that the line says "Your game will be updated in: ...". If not, choose the folder that **contains** `TLBB-Offline`.

## Move the game

1. Close the game and the launcher.
2. Move the whole `TLBB-Offline` folder.
3. Start `TLBB.exe` in the new place, press **Play** and agree to the repair. Windows asks for permission once.

## Stop and uninstall

- **Stop Server** in the launcher stops the server. Characters are kept.
- Uninstall with Windows **Apps & features**. It asks whether to keep your characters.

## If something doesn't work

| Problem | Try this |
|---|---|
| "Docker Desktop was not found" | Install Docker Desktop, start it once, then run Setup again |
| "The Setup folder is incomplete" | Unzip all three parts into the same folder |
| "Game.exe disappeared after unpacking" | Your antivirus moved it. Look in its history |
| "The server is not running" | Wait until Docker Desktop says it is running, then press **Play** again |
| "The game folder was moved" | Press **Play** and agree to the repair |
| You pressed Play by mistake | Close the launcher while the game is starting: that cancels it |
