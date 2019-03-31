## Sections
* [Requirements](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Chat-Format#requirements-top)
* [Understanding Chat Formatting](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Chat-Format#understanding-chat-formatting-top)
* [Creating a New Group](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Chat-Format#creating-a-new-group-top)
* [Placeholders](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Chat-Format#placeholders-top)

## Chat Format

Chat format is a simple yet powerful per-group chat formatting feature that players will automatically be placed in their format group, depending on what permission group they are in. A default chat format is added so if the players format group doesn’t exist for their permissions group, they will be placed in the default format group automatically.

## Requirements [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Chat-Format)

To use the chat format feature it has a couple requirements. It requires Vault and a permissions plugin to run. The plugin needs these plugins since players are placed in their group automatically. So you need a permissions plugin to create a group, and its Vaults responsibility to do the rest. Without a permissions plugin, vault wont know what group you are in and will break the chat formatting feature. Without vault players wouldn't be placed in a format group automatically.

## Understanding Chat Formatting [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Chat-Format)

This area will help you understand the chat formatting feature as simple as possible.

This is the main section of the config, I'm gonna try and break it down so everyone can understand it and know how to use it properly.
```
Chat_Format:

  Enable: true

  Default_Format: "&8[&7Default&8] &7{player} &9> &7{message}"

  Groups:
    Default: 
      Format: "&8[&7Default&8] &7{player} &9> &7{message}"
    VIP: 
      Format: "&8[&5VIP&8] &7{displayname} &9> &7{message}"
    Moderator: 
      Format: "&b[&6Moderator&b] &a[&b{world}&a] &b{player} &9> &e{message}"
```

```  
Default_Format: "&8[&7Default&8] &7{player} &9> &7{message}" 
```

This part is the Default_Format section, what this part of the section does is it puts players in this group if their permissions group doesn't exist in the second part of this section. 
So lets say you only have a few permission groups in your chat format section, Default, VIP, and Moderator, but you are placed in the owners group from your permissions plugin. What chat manager will do if put you in the Default_Group section since your group doesn't exist in the Groups section. 

# Creating a New Group [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Chat-Format)

If you want to create a new chat format group please follow these steps.
This is whats currently in your config by default.
```
Groups:
    Default: 
      Format: "&8[&7Default&8] &7{player} &9> &7{message}"
    VIP: 
      Format: "&8[&5VIP&8] &7{displayname} &9> &7{message}"
    Moderator: 
      Format: "&b[&6Moderator&b] &a[&b{world}&a] &b{player} &9> &e{message}"
```

1. To create a new group you first need to create it in your permissions plugin.
Lets create the group owner and add our permissions and prefix/ suffix to the group (You can add the permissions and prefix/ suffix after your done setting up the chat format is you want).

```  
  Owner:
    permissions:
    - '*'
    options:
      prefix: '&b[&6Owner&b] &b'
```

2. Now to create a new format group you just need to do is add this to the groups section to your config.

```
    Owner:
      Format: "&b[&6Owner&b] &b{player} &9>> &e{message}"
```

3. You need to first add the permissions group name in the file. `Owner:` Make sure you add four spaces then add the name. Make sure the name is exactly whats in the permissions file, its case sensitive.

4. Then you add `Format:` right under `Owner:`. Make sure you add six spaces before you add "Format:".

5. Then you create the format you want to use for the rank, you can add as much as you want to it, but be careful, it can make your chat look a mess. 

6. Finally press save, then reload the config (/ChatManager Reload) then you're done.

After all that the section should look like this.
```
Groups:
    Default: 
      Format: "&8[&7Default&8] &7{player} &9> &7{message}"
    VIP: 
      Format: "&8[&5VIP&8] &7{displayname} &9> &7{message}"
    Moderator: 
      Format: "&b[&6Moderator&b] &a[&b{world}&a] &b{player} &9> &e{message}"
    Owner:
      Format: "&b[&6Owner&b] &b{player} &9>> &e{message}"
```

You can add/ remove as many groups as you'd like, there is no limit!

## Placeholders [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Chat-Format)

This is a list of all the available placeholders you can use in the chat format, not counting ones from PlaceholderAPI.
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
You can use 1000+ other placeholders from PlaceholderAPI!
```
If you wish to use PlaceholderAPI's placeholders, you can find them [here](https://www.spigotmc.org/wiki/placeholderapi-placeholders/).