# Frequently Asked Questions

### Why isn't chat manager working?
If chat manager isn't working please go in console and restart the server and look at the start up messages, this will tell you if something is wrong. If there are error messages please try and read them yourself to resolve the issue to join the discord server and request for help.

The most common causes of this problem could be caused by not having Vault on your server. Vault is a dependency and is required to use chat manager.

### Why isn't the chat format working?
First, make sure you have both Vault and a Permissions Plugin on your server (I.E. PermissionsEx, LuckPerms, etc). SuperPerms is NOT supported and the plugin will throw errors if you are using that plugin. The chat format is case sensitive, so the group name has to be spelt exactly how its spelt with your permissions plugin. If you're using LuckPerms groups are automatically set to lowercase, so in chat managers config make sure all your groups are lowercase if you are using LuckPerms.

### Private Message Problems.
There is a problem with private messages due to the JSON format. The issue is caused by sending a very long message causing it to become a second row of text resulting in the second line resetting the chat color and making it white. There is a temporary fix in the config to stop this from happening, disable the Enable_JSON boolean in the config and the problem will be fixed.\n
If private message isn't working at all, or incorrectly and sends something like "null:{message}" make sure the config is updated correctly, there has been changed to the private message section in the config, so if those changes are not placed it can result in a problem like that.