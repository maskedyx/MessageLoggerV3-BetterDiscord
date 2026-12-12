# Message Logger Plugin for BetterDiscord

![image](https://user-images.githubusercontent.com/3626859/227771052-c11bf222-8729-4855-915a-6fc9fd6f6948.png)

This plugin saves all deleted and purged messages, as well as all edit history and ghost pings. It also has highly configurable ignore options, and allows restoring deleted messages after restarting Discord.

## Installation

1. Make sure you have BetterDiscord installed. You can download it from [here](https://betterdiscord.app/).
2. Download the latest version of the plugin from this repository.
3. Save the plugin file in your BetterDiscord plugins folder. You can access this folder by going to User Settings > Plugins > Open Plugin Folder.
4. Refresh Discord by pressing `Ctrl+R` or `Cmd+R` on Mac.

## Requirements

The plugin is self-contained and only needs a recent version of BetterDiscord (the built-in `BdApi`). It no longer uses `ZeresPluginLibrary` or `XenoLib` — both libraries are end-of-life and break with current Discord builds.

If either library is still installed, the plugin offers to delete it on first start. Accept that prompt (Discord reloads once) or remove the library files manually from the plugins folder.

## Configuration

The plugin has several configurable options, including ignore options for specific users, channels, and message contents. To access the configuration menu, go to User Settings > Plugins > MessageLoggerV2 > Settings.

## Usage

Once installed, the plugin will automatically start logging deleted and purged messages, as well as edit history and ghost pings. You can open the logs with the book icon in the channel toolbar, or by right clicking a message/channel and picking the Message Logger submenu.

## Notes

- Log data is stored by BetterDiscord as `MessageLoggerV2Data.config.json` in the plugins folder, so logs from earlier versions are picked up automatically.
- If the plugin fails to start after a Discord update, check the console (`Ctrl+Shift+I`) for errors and make sure this file is up to date.