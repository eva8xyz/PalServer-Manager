# PalServer-Manager

PalServer-Manager is a simple tool to manage and restart your Palworld Dedicated Server via a Discord bot.

## Install
This project only supports Windows.
Please download the application from the [Releases](../../releases) page.


## Prerequisites

Before starting, make sure you have Python installed on your system.

### Installing Python (If not already installed)
1. Open your Command Prompt (cmd).
2. Run the following command:
   winget install python
3. Python will be installed automatically.

---

## 1. Initial Setup

Extract the downloaded ZIP file and place the .bat and .py files in any directory of your choice.

### [1-1] Configuring 'restartpalserver.bat'
1. Open 'restartpalserver.bat' using a text editor (e.g., Notepad).
2. Find the following line:
   cd /d "C:\Program Files (x86)\Steam\steamapps\common\PalServer"
3. Change this path to the directory where your 'PalServer.exe' is located. If it is different from the default path, update it and save the file.

> [!IMPORTANT]  
> Make sure to keep the path inside the double quotes (""). Removing them will cause the script to fail.

### [1-2] Registering Your App on Discord Developer Portal
1. Go to the Discord Developer Portal (https://discord.com/developers/applications) and create a new application.
2. Navigate to the Bot tab to generate and retrieve your Bot Token.
   *(Note: The token will only be displayed once, so make sure to copy and save it in a secure place.)*
3. Go to the OAuth2 tab, open the URL Generator, and check the following Scopes:
   - bot
   - applications.commands

### [1-3] Setting Up Server Roles
Create a specific role in your Discord server for the bot (you can skip this if you want to use an existing role).

> [!WARNING]  
> Since this bot has permission to restart your server, it is highly recommended to assign this privilege only to trusted roles, such as Administrators, to prevent unauthorized access.

### [1-4] Getting the Role ID
1. Enable Developer Mode in your Discord settings (User Settings > Advanced > Developer Mode).
2. Go to your Server Settings > Roles, click the '...' next to the role you created, and select Copy Role ID.

### [1-5] Configuring 'bot.py'
Open 'bot.py' in a text editor or IDE (such as VSCode) and update the following settings:

#### Line 10: Bot Token
BOT_TOKEN = "Paste_BOT_Token_Here"

Replace "Paste_BOT_Token_Here" with the Bot Token you retrieved in step [1-2].
> [!IMPORTANT]  
> Keep the token inside the double quotes ("").

#### Line 13: Allowed Role ID
ALLOWED_ROLE_ID = 123456789012345678

Replace 123456789012345678 with the Role ID you copied in step [1-4]. *(Do not use quotes for this number)*

#### Line 16: Path to 'restartpalserver.bat'
BAT_PATH = r"C:\Program Files (x86)\Steam\steamapps\common\PalServer\restartpalserver.bat"

Replace this path with the actual file path to your 'restartpalserver.bat'.
> [!IMPORTANT]  
> Keep the path inside the double quotes ("").

#### Line 19: Server Port
PAL_PORT = 8211

If your Palworld server runs on a port other than the default 8211, change this number.
*You can verify your port number in your server console (e.g., Running Palworld dedicated server on :8211).*

### [1-6] Configuring 'start_bot.bat'
1. Open 'start_bot.bat' in a text editor.
2. Find the following line:
   cd /d "C:\Program Files (x86)\Steam\steamapps\common\PalServer"
3. Change this path to the folder where your 'bot.py' is located. Update it and save.
> [!IMPORTANT]  
> Keep the path inside the double quotes ("").

### [1-7] Inviting the Bot to Your Server
In the Discord Developer Portal, go to the Installation tab under your application settings, copy the Install Link, open it in your browser, and invite the bot to your server.

---

## 2. Running the Bot

To start the Discord bot, simply run 'start_bot.bat'.

---

## 3. Bot Commands

Once the bot is online, you can use the following slash commands in Discord:

### /palport
Checks the current running status of the Palworld server.

### /palrestart
Automatically executes 'restartpalserver.bat' to restart the server. The bot will send a notification message once the restart is complete.

---

## License & Support

- Author: [eva8xyz](https://github.com/eva8xyz)
- License: This project is licensed under the MIT License. You are free to modify and redistribute it. If you redistribute this tool, we would appreciate it if you could credit the original GitHub repository (optional).

### Issues & Contributions
For bug reports, feature requests, or inquiries, please open an Issue or submit a Pull Request on this GitHub repository.
