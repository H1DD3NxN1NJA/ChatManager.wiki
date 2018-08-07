## Chat Format

Chat format is a simple yet powerful per-group chat formatting feature that players will automatically be placed in their format group, depending on what permission group they are in. A default chat format is added so if the players format group doesn’t exist, they will be placed in the default format by default. 

## Requirements

To use the chat format feature it has a couple requirements. It requires Vault and a permissions plugin to run. The plugin needs these plugins since players are automatically placed in their format group, that cant happen by itself. So you need a permissions plugin to create a group, and its Vaults responsibility to do the rest. Without a permissions plugin, vault wont know what group you are in and will break the chat formatting feature. Without vault players wouldn't be placed in a format group automatically.

## Chat Format Help

This area will help you set-up and configure the chat formatting feature as easy as possible.

```
Chat_Format:

  Enable: true

  #This will only be used if the players permission group isn't on the bottom of this section.
  Default_Format: "&8[&7Default&8] &7{player} &9> &7{message}"

  #Chat Formats are set depending on what permission group the player is in.
  #If a player is in the permission group named "Default" they will have the default chat format.
  Groups:
    Default: 
      Format: "&8[&7Default&8] &7{player} &9> &7{message}"
    VIP: 
      Format: "&8[&5VIP&8] &7{displayname} &9> &7{message}"
    Moderator: 
      Format: "&b[&6Moderator&b] &a[&b{world}&a] &b{player} &9> &e{message}"```