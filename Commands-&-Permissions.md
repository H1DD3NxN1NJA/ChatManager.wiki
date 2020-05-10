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

## Commands & Permissions [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions)
| Command | Permission | Description |
| :----- | :----- | :----- |
| ChatManager | No Permission | Main command for the plugin ChatManager that shows the author, and version of the plugin. |
| ChatManager help | No Permission | Display the help page. |
| ChatManager reload | ChatManager.Reload | Reloads all the configuration files. |
| ChatManager debug | ChatManager.Debug | Debug chat managers configuration files. |
| ChatManager preview \<title> \<firstjoin:join> | chatmanager.preview.title | Preview title messages. |
| ChatManager preview \<actionbar> \<firstjoin:join> | chatmanager.preview.actionbar | Preview actionbar messages. |
| AntiSwear help | ChatManager.AntiSwear | Shows a list of commands for the anti-swear feature. |
| AntiSwear add <word<word>> | ChatManager.AntiSwear.Add | Blacklists a word so people cant type it in chat. |
| AntiSwear remove <word<word>> | ChatManager.AntiSwear.Remove | Removes a word from the list of banned words. |
| AntiSwear list | ChatManager.AntiSwear.List | Shows a list of all the blocked swear words. |
| AutoBroadcast help | ChatManager.AutoBroadcast | Shows a list of commands for the auto broadcast feature. |
| AutoBroadcast add <world<world>> <message<message>> | ChatManager.AutoBroadcast.Add | Add a new broadcast message to a specific world. |
| AutoBroadcast create <world<world>> <message<message>> | ChatManager.AutoBroadcast.Create | Create a new world for auto broadcast messages to be sent in.
| AutoBroadcast list <world<world>> | ChatManager.AutoBroadcast.List | Shows a list of all the broadcasted messages in a world. |
| BannedCommands help | ChatManager.BannedCommands | Shows a list of commands for the banned comamnds feature. |
| BannedCommands add <command<command>> | ChatManager.BannedCommands.Add | Adds a commands to the list of banned commands. |
| BannedCommands remove <command<command>> | ChatManager.BannedCommands.Remove | Removes a command from the list of banned commands. |
| BannedCommands list | ChatManager.BannedCommands.List | Shows a list of all the banned commands. |
| Announcement <message<message>> | ChatManager.Announcement | Sends an announcement message to the entire server. |
| Broadcast <message<message>> | ChatManager.Broadcast | Broadcast a message to the entire server. |
| ChatRadius | ChatManager.ChatRadius | Shows a list of commands for chat radius. |
| ChatRadius Local | ChatManager.ChatRadius.Local | Enables local chat. |
| ChatRadius Global | ChatManager.ChatRadius.Global | Enables global chat. |
| ChatRadius World | ChatManager.ChatRadius.World | Enables world chat. |
| ChatRadius Spy | ChatManager.ChatRadius.Spy | Enables spy chat. Players will be able to see messages in all channels. |
| ClearChat | ChatManager.ClearChat | Clears chat for everyone on the server. |
| Colors | ChatManager.Colors | Shows a list of color codes. |
| CommandSpy | ChatManager.CommandSpy | See what commands everyone types on the server. |
| Formats | ChatManager.Formats | Shows a list of all the format codes. |
| List | ChatManager.Lists.Players | Shows a list of all the players that are currently online. |
| Message <player<player>> <message<message>> | ChatManager.Message | Sends a private message to the specified player. |
| Message <self<self>> <message<message>> | ChatManager.Message.Self | Sends a private message to yourself. |
| MuteChat | ChatManager.MuteChat | Mutes the server chat preventing players from talking in chat. |
| MuteChat -s | ChatManager.MuteChat.Silent | Mutes the server chat silently preventing players from talking in chat. |
| MOTD | No Permission | Shows the servers message of the day. |
| Perworldchat bypass | ChatManager.PerWorldChat.Bypass | Allow players to see what you type in chat in every world. |
| Ping | ChatManager.Ping | Shows your current ping. |
| Ping [player] | ChatManager.Ping.Others | Shows other players current ping. | 
| Reply <message<message>> | ChatManager.Reply | Quickly reply to the last player to message you. |
| Rules | ChatManager.Rules | Shows a list of the server rules. |
| Socialspy | ChatManager.Socialspy | Spy on players and see what they message to other players. |
| Staff | ChatManager.Lists.Staff | Shows a list of all the staff members that are currently online. |
| StaffChat [message] | ChatManager.StaffChat | Send private messages to all staff on the server. |
| Togglechat | ChatManager.ToggleChat | Blocks players from receiving any chat messages. |
| TogglePM | ChatManager.TogglePM | Blocks players from sending private messages to you. |
| Warning <message<message>> | ChatManager.Warning | Send out a warning message to everyone on the server. |

## Bypass Permissions [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions)
| Permission | Description |
| :--------- | :---------- |
| ChatManager.Bypass.All | Players with this permission can bypass every checker this plugin has. |
| ChatManager.Bypass.AFK | Players with this permission can send private messages to players that are AFK. |
| ChatManager.Bypass.AntiAdvertising | Bypass the anti advertising check so players can advertise in chat. |
| ChatManager.Bypass.AntiBot | Bypass the anti-bot checker so you can talk in chat and use commands without moving when you join the server. |
| ChatManager.Bypass.AntiSwear | Bypass the anti swear checker so players can swear in chat. |
| ChatManager.Bypass.AntiUnicode | Bypass the anti unicode checker so players can use special chat characters. |
| ChatManager.Bypass.BannedCommands | Bypass the banned commands checker so players can use blacklisted commands.|
| ChatManager.Bypass.Caps | Bypass the anti-caps checker so players can use caps in chat. |
| ChatManager.Bypass.ChatDelay | Bypass the chat delay so players can spam in chat. |
| ChatManager.Bypass.ChatRadius | Bypass the chat radius checker so you can see what everyone is saying in chat. |
| ChatManager.Bypass.ClearChat | Bypass the clear chat so players chat wont be cleared. |
| ChatManager.Bypass.ClearChat.OnJoin | Players with this permission wont have their chat cleared when they join the server. |
| ChatManager.Bypass.ColonCommands | Players with this permission can use colons in commands. |
| ChatManager.Bypass.CommandDelay | Bypass the command delay so player can spam commands. |
| ChatManager.Bypass.CommandSpy | Players with this permission cannot be spied on when they type commands. |
| ChatManager.Bypass.Dupe.Chat | Players with this permission can repeat messages without being stopped. |
| ChatManager.Bypass.Dupe.Command | Players with this permission can repeat commands without being stopped. |
| ChatManager.Bypass.Grammar | Players with this permission can talk in chat without the grammar checker messing with their messages. |
| ChatManager.Bypass.Ignored | This permission will allow players to send private messages to players that are ignoring them. |
| ChatManager.Bypass.MuteChat | Players with this permission can talk in chat when the chat is muted. |
| ChatManager.Bypass.SocialSpy | Players with this permission cant be spied on with social spy. |
| ChatManager.Bypass.Spectator | Players with this permission can send private messages to players in spectator mode. |
| ChatManager.Bypass.TogglePm | Players with this permission can send private messages to players that has pm's disabled|
| ChatManager.Bypass.Vanish | This permission will allow players to send private messages to players that are in vanish. |

## Silent Permissions [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions)
| Permission | Description |
| :--------- | :---------- |
| ChatManager.Silent.Join | Players with this permission can join the server silently. |
| ChatManager.Silent.Quit | Players with this permission can quit the server silently. |
| ChatManager.Silent.FirstJoin | Players with this permission can join the server for the first time silently . |

## Chat Color and Format Permissions [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions)
| Permission | Description |
| :--------- | :---------- |
| ChatManager.Formats.All | Players with this permission can use all color codes and format codes in chat. |
| ChatManager.Format.Bold | Players with this permission can use bold in chat. |
| ChatManager.Format.Color | Players with this permission can use color codes in chat. |
| ChatManager.Format.Italic | Players with this permission can use italic in chat. |
| ChatManager.Format.Magic | Players with this permission can use magic in chat. |
| ChatManager.Format.Strikethrough | Players with this permission can use strikethrough in chat. |
| ChatManager.Format.Underline | Players with this permission can use underline in chat. |
| ChatManager.Sign.Color | Players with this permission can use color codes on signs. |
| ChatManager.Sign.Format | Players with this permission can use format codes on signs. |

## Notification Permissions [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions)
| Permission | Description |
| :--------- | :---------- |
| ChatManager.Notify.All | Players with this permission gains access to every notification permission. |
| ChatManager.Notify.AntiAdvertising | Players with this permission will get notified in chat when a player advertises with their exact message. |
| ChatManager.Notify.AntiSwear | Players with this permission will get notified in chat when a player swears with their exact message. |
| ChatManager.Notify.AntiUnicode | Players with this permission will get notified in chat when a player uses special chat characters with their exact message. |
| ChatManager.Notify.BannedCommands | Players with this permission will get notified in chat when a executes a banned command with their exact message. |

## Other Permissions [(top)](https://github.com/H1DD3NxN1NJA/ChatManager/wiki/Commands-&-Permissions)
| Permission | Description |
| :--------- | :---------- |
| ChatManager.ChatRadius.All | Players with this permission will access all chat radius channels. |
| ChatManager.Commands.All | Players with this permission can execute every command the plugin has. |
| ChatManager.Staff | Players with this permission will be shown in the staff list. |
| ChatManager.* | Player with this permission gains access to everything chat manager has to offer. |