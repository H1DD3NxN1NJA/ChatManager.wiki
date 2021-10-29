# Chat Manager

ChatManager has a lot of commands and permissions, so please read this page entirely before asking for help. 

## Sections
* [Information](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions#information-top)
* [Commands & Permissions](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions#commands--permissions-top)
* [Bypass Permissions](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions#bypass-permissions-top)
* [Silent Permissions](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions#silent-permissions-top)
* [Chat Color and Format Permissions](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions#chat-color-and-format-permissions-top)
* [Notification Permissions](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions#notification-permissions-top)
* [Other Permissions](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions#other-permissions-top)

## Information [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions)
**Please note that commands with the arguments [] or <> in /chatmanager help are either required or optional**

* Arguments surrounded with <> are required.
* Arguments surrounded with [] are optional.
* Arguments such as <player<player>> must be replaced with a players name.
* Arguments such as <message<message>> must be replaced with a message, the message can be as long as you want it to be.
* Arguments such as <world<world>> must be replaced with one of your worlds name.
* Arguments such as <word<word>> must be without spaces to be added to the list of swear words.
* Arguments such as <command<command>> must be used without a "/" or the command wont be blacklisted.

## Commands and Permissions [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions)
| Command | Permission | Description |
| :----- | :----- | :----- |
| ChatManager | No Permission | Main command for the plugin ChatManager that shows the author, and version of the plugin. |
| ChatManager help | No Permission | Display the help page. |
| ChatManager reload | chatmanager.reload | Reloads all the configuration files. |
| ChatManager debug | chatmanager.debug | Debug chat managers configuration files. |
| AntiSwear help | chatmanager.antiswear | Shows a list of commands for the anti-swear feature. |
| AntiSwear add <word<word>> | chatmanager.antiswear.add | Blacklists a word so people cant type it in chat. |
| AntiSwear remove <word<word>> | chatmanager.antiswear.remove | Removes a word from the list of banned words. |
| AntiSwear list | chatmanager.antiswear.list | Shows a list of all the blocked swear words. |
| AutoBroadcast help | chatmanager.autobroadcast | Shows a list of commands for the auto broadcast feature. |
| AutoBroadcast add <world<world>> <message<message>> | chatmanager.autobroadcast.add | Add a new broadcast message to a specific world. |
| AutoBroadcast create <world<world>> <message<message>> | chatmanager.autobroadcast.create | Create a new world for auto broadcast messages to be sent in.
| AutoBroadcast list <world<world>> | chatmanager.autobroadcast.list | Shows a list of all the broadcasted messages in a world. |
| BannedCommands help | chatmanager.bannedcommands | Shows a list of commands for the banned comamnds feature. |
| BannedCommands add <command<command>> | chatmanager.bannedcommands.add | Adds a commands to the list of banned commands. |
| BannedCommands remove <command<command>> | chatmanager.bannedcommands.remove | Removes a command from the list of banned commands. |
| BannedCommands list | chatmanager.bannedcommands.list | Shows a list of all the banned commands. |
| Announcement <message<message>> | chatmanager.announcement | Sends an announcement message to the entire server. |
| Broadcast <message<message>> | chatmanager.broadcast | Broadcast a message to the entire server. |
| ClearChat | chatmanager.clearchat | Clears chat for everyone on the server. |
| Colors | chatmanager.colors | Shows a list of color codes. |
| CommandSpy | chatmanager.commandspy | See what commands everyone types on the server. |
| Formats | chatmanager.formats | Shows a list of all the format codes. |
| List | chatmanager.lists.players | Shows a list of all the players that are currently online. |
| Message <player<player>> <message<message>> | chatmanager.message | Sends a private message to the specified player. |
| Message <self<self>> <message<message>> | chatmanager.message.self | Sends a private message to yourself. |
| MuteChat | chatmanager.mutechat | Mutes the server chat preventing players from talking in chat. |
| MuteChat -s | chatmanager.mutechat.silent | Mutes the server chat silently preventing players from talking in chat. |
| MOTD | No Permission | Shows the servers message of the day. |
| Perworldchat bypass | chatmanager.perworldchat.bypass | Allow players to see what you type in chat in every world. |
| Ping | chatmanager.ping | Shows your current ping. |
| Ping [player] | chatmanager.ping.others | Shows other players current ping. | 
| Reply <message<message>> | chatmanager.reply | Quickly reply to the last player to message you. |
| Rules | chatmanager.rules | Shows a list of the server rules. |
| Socialspy | chatmanager.socialspy | Spy on players and see what they message to other players. |
| Staff | chatmanager.lists.staff | Shows a list of all the staff members that are currently online. |
| StaffChat [message] | chatmanager.staffchat | Send private messages to all staff on the server. |
| Togglechat | chatmanager.toggle.chat | Blocks players from receiving any chat messages. |
| Togglementions | chatmanager.toggle.mentions | Blocks players from receiving any mention notifications. |
| TogglePM | chatmanager.toggle.pm | Blocks players from sending private messages to you. |
| Warning <message<message>> | chatmanager.warning | Send out a warning message to everyone on the server. |

## Chat Radius Commands and Permissions [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions)
| Command | Permission | Description |
| :--------- | :----- | :----- |
| ChatRadius | chatmanager.chatradius | Shows a list of commands for chat radius. |
| ChatRadius Local | chatmanager.chatradius.local | Enables local chat. |
| ChatRadius Global | chatmanager.chatradius.global | Enables global chat. |
| ChatRadius World | chatmanager.chatradius.world | Enables world chat. |
| ChatRadius Spy | chatmanager.chatradius.spy | Enables spy chat. Players will be able to see messages in all channels. |
| | chatmanager.chatradius.global.override | Permission to enable global chat with the override symbol. |
| | chatmanager.chatradius.local.override | Permission to enable local chat with the override symbol. |
| | chatmanager.chatradius.world.override | Permission to enable world chat with the override symbol. |
| | chatmanager.chatradius.all | Players with this permission will access all chat radius channels. |

## Bypass Permissions [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions)
| Permission | Description |
| :--------- | :---------- |
| chatmanager.bypass.afk | Players with this permission can send private messages to players that are AFK. |
| chatmanager.bypass.antiadvertising | Bypass the anti advertising check so players can advertise in chat. |
| chatmanager.bypass.antibot | Bypass the anti-bot checker so you can talk in chat and use commands without moving when you join the server. |
| chatmanager.bypass.antiswear | Bypass the anti swear checker so players can swear in chat. |
| chatmanager.bypass.antiunicode | Bypass the anti unicode checker so players can use special chat characters. |
| chatmanager.bypass.bannedcommands | Bypass the banned commands checker so players can use blacklisted commands.|
| chatmanager.bypass.caps | Bypass the anti-caps checker so players can use caps in chat. |
| chatmanager.bypass.chatdelay | Bypass the chat delay so players can spam in chat. |
| chatmanager.bypass.chatradius | Bypass the chat radius checker so you can see what everyone is saying in chat. |
| chatmanager.bypass.clearchat | Bypass the clear chat so players chat wont be cleared. |
| chatmanager.bypass.clearchat.onjoin | Players with this permission wont have their chat cleared when they join the server. |
| chatmanager.bypass.coloncommands | Players with this permission can use colons in commands. |
| chatmanager.bypass.commanddelay | Bypass the command delay so player can spam commands. |
| chatmanager.bypass.commandspy | Players with this permission cannot be spied on when they type commands. |
| chatmanager.bypass.dupe.chat | Players with this permission can repeat messages without being stopped. |
| chatmanager.bypass.dupe.command | Players with this permission can repeat commands without being stopped. |
| chatmanager.bypass.grammar | Players with this permission can talk in chat without the grammar checker messing with their messages. |
| chatmanager.bypass.ignored | This permission will allow players to send private messages to players that are ignoring them. |
| chatmanager.bypass.mutechat | Players with this permission can talk in chat when the chat is muted. |
| chatmanager.bypass.socialspy | Players with this permission cant be spied on with social spy. |
| chatmanager.bypass.spectator | Players with this permission can send private messages to players in spectator mode. |
| chatmanager.bypass.togglepm | Players with this permission can send private messages to players that has pm's disabled|
| chatmanager.bypass.vanish | This permission will allow players to send private messages to players that are in vanish. |

## Chat Color and Format Permissions [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions)
| Permission | Description |
| :--------- | :---------- |
| chatmanager.formats.all | Players with this permission can use all color codes and formats in chat. |
| chatmanager.color.all | Players with this permission can all color codes in chat. |
| chatmanager.format.all | Players with this permission can use format codes in chat. |
| chatmanager.sign.color | Players with this permission can use color codes on signs. |
| chatmanager.sign.format | Players with this permission can use format codes on signs. |
| chatmanager.color.a | Players with this permission can use the color code &a in chat. |
| chatmanager.color.b | Players with this permission can use the color code &b in chat. |
| chatmanager.color.c | Players with this permission can use the color code &c in chat. |
| chatmanager.color.d | Players with this permission can use the color code &d in chat. |
| chatmanager.color.e | Players with this permission can use the color code &e in chat. |
| chatmanager.color.f | Players with this permission can use the color code &f in chat. |
| chatmanager.color.0 | Players with this permission can use the color code &0 in chat. |
| chatmanager.color.1 | Players with this permission can use the color code &1 in chat. |
| chatmanager.color.2 | Players with this permission can use the color code &2 in chat. |
| chatmanager.color.3 | Players with this permission can use the color code &3 in chat. |
| chatmanager.color.4 | Players with this permission can use the color code &4 in chat. |
| chatmanager.color.5 | Players with this permission can use the color code &5 in chat. |
| chatmanager.color.6 | Players with this permission can use the color code &6 in chat. |
| chatmanager.color.7 | Players with this permission can use the color code &7 in chat. |
| chatmanager.color.8 | Players with this permission can use the color code &8 in chat. |
| chatmanager.color.9 | Players with this permission can use the color code &9 in chat. |
| chatmanager.format.k | Players with this permission can use the format code &k in chat. |
| chatmanager.format.l | Players with this permission can use the format code &l in chat. |
| chatmanager.format.m | Players with this permission can use the format code &m in chat. |
| chatmanager.format.n | Players with this permission can use the format code &n in chat. |
| chatmanager.format.o | Players with this permission can use the format code &o in chat. |
| chatmanager.format.r | Players with this permission can use the format code &r in chat. |

## Notification Permissions [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions)
| Permission | Description |
| :--------- | :---------- |
| chatmanager.notify.antiadvertising | Players with this permission will get notified in chat when a player advertises with their exact message. |
| chatmanager.notify.antiswear | Players with this permission will get notified in chat when a player swears with their exact message. |
| chatmanager.notify.antiunicode | Players with this permission will get notified in chat when a player uses special chat characters with their exact message. |
| chatmanager.notify.bannedcommands | Players with this permission will get notified in chat when a executes a banned command with their exact message. |
| chatmanager.notify.all | Players with this permission gains access to every notification permission. |

## Other Permissions [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions)
| Permission | Description |
| :--------- | :---------- |
| chatmanager.mention | Players with this permission will be allowed to send mention notifications to other players.|
| chatmanager.mention.everyone | Players with this permission can send mention notifications to everyone on the server.|
| chatmanager.staff | Players with this permission will be shown in the staff list. |
| chatmanager.commands.all | Players with this permission can execute every command. |
| chatmanager.bypass.all | Players with this permission can bypass every check. |
| chatmanager.* | Player with this access to every command and permission.  |