# Frequently Asked Questions

### Why isn't chat manager working?
If chat manager isn't working please go in console and restart the server and look at the start up messages, this will tell you if something is wrong. If there are error messages please try and read them yourself to resolve the issue to join the discord server and request for help.

The most common causes of this problem could be caused by not having Vault on your server. Vault is a dependency and is required to use chat manager.

### Why isn't the chat format working?
First, make sure you have both Vault and a Permissions Plugin on your server (I.E. PermissionsEx, LuckPerms, etc). SuperPerms is NOT supported and the plugin will throw errors if you are using that plugin. The chat format is case sensitive, so the group name has to be spelt exactly how its spelt with your permissions plugin. If you're using LuckPerms groups are automatically set to lowercase, so in chat managers config make sure all your groups are lowercase if you are using LuckPerms.

### Private message problems.
There is a problem with private messages due to the JSON format. The issue is caused by sending a very long message causing it to become a second row of text resulting in the second line resetting the chat color and making it white. There is a temporary fix in the config to stop this from happening, disable the Enable_JSON boolean in the config and the problem will be fixed.

If private message isn't working at all, or incorrectly and sends something like "null:{message}" make sure the config is updated correctly, there has been changed to the private message section in the config, so if those changes are not placed it can result in a problem like that.

### Can I disable commands?
You cannot disable the commands in chat manager. This a highly asked question, especially for the private message command, but you can't disable any of the commands.

### What are the available placeholders?
Chat Manager has a lot of placeholders built into the plugin. If you wish to use more placeholders every message has PlaceholderAPI support, so there are thousands of available placeholders.
Available built in Placeholders:
```
-- Chat Manager's Placeholders --
{message} - Shows the players message.
{player} - Shows the players name.
{displayname} - Shows the players displayname.
{world} - Shows the world the player is currently in.
-- DeluxeTags Placeholders - Requires DeluxeTags --
{deluxetag_tag}
-- Vault Placeholders - Requires Vault --
{vault_prefix} - Shows the players prefix.
{vault_suffix} - Shows the players suffix.
{vault_rank} - Shows the players rank.
-- Essentials Placeholders - Requires Essentials --
{ess_player_balance} - Shows the players balance.
{ess_player_nickname} - Shows the players nickname.
-- Factions Placeholders - Requires MassiveCore Factions --
{factions_faction} - Shows the players faction name.
{factions_role_prefix} - Shows the players role (-|+|*|**).
{factions_role_name} - Shows the players role name (Member, Officer, Leader).
{factions_player_power} - Shows the players current power level.
{factions_player_max_power} - Shows the players max power level.
{factions_faction_power} - Show the factions current power level.
{factions_faction_max_power} - Shows the factions max power level.
```
Most of these placeholders can be used on the Chat Format, Join/Quit/First Join messages, MOTD, and Auto Broadcast.