Here's a description of how the bot manages the nicknames per channel.
---
### !nick
- **Description:** This commands let you register or delete a nickname for a user in your server.
- **Usage:** 
    - *"Nickname":* The new nickname you want to assign to a player or yourself
    - *"Channel_Name":* The current name of the channel you want to set/delete the player's nickname. In other words, when the player joins this channel, his/her nickname will change for the one registered.
    - *@Target_User*: (Optional) Is a mention to a user in the server.  
```
    !nick register "Nickname" "Channel_Name" [@Target_User]  
    !nick delete "Nickname" "Channel_Name" [@Target_User]  
```
- **Permissions**:  Requires `Admin` or `Master` role to assign nicknames to other users in the server.
- **Bot use**: The bot will keep track of users nickname's changes through GUI automatically.
----

### !nickname
- **Description:** Updates automatically the nicknames when using Discord GUI instead of command line.
- **Usage:**
```
    //BOT USE ONLY
    //Triggered automatically when someone changes a nickname in the server.
```
- **Permissions**:  Everyone who can change nicknames in server.
---
### !ping
- **Description:** Your friendly ping-pong command.
- **Usage:**
```
      !ping
```
- **Permissions**:  Everyone.
----