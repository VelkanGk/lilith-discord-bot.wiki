Here's a complete description of commands available in the bot.

---
### !choose
- **Description:** Choose one frome a given set of options.
- **Usage:**
```
      !choose [option 1]|[option 2]|...|[option n]
      !choose apple|banana|grapes|peach
```
- **Permissions**:  Everyone.
---
### !flush
- **Description:** Clear up to 99 messages from the channel history.
- **Usage:**
```
    !flush
    (requires written confirmation [yes|no] within 5 seconds.)
```
- **Permissions**:  Requires `Admin` role.
----
### !getfile
- **Description:** Get a copy of the `nicknameTracker.json` file in a direct message or any other file in the `config` folder.
- **Usage:**
```
    !getfile [file_name]
    !getfile nicknameTracker.json
```
- **Permissions**:  Requires `Admin` role.
----
### !help
- **Description:** List all commands and a brief description.
- **Usage:**
```
    !help
    ![command] info
```
- **Permissions**:  Everyone.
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
### !roll
- **Description:** Lets you roll N group of dice with N modifiers to total value, also shows you the rolls result separately for your convenience.
- **Usage:**
```
      !2d20+2-1
      !1d20-5,1d20+2
      !roll 1d20
      !roll 3d6,2d10-4
```
- **Permissions**:  Everyone.
----
### !settings
- **Description:** Lets you change the prefix used in this bot (you can also change it directly in `config.json`), see the current settings and allow the experimental functions.
- **Usage:**
```
    !settings prefix [character]
    !settings current_settings
    !settings experimental_commands [on|off]
```
- **Permissions**:  Requires `Admin` role.
---

### !vtm
- **Description:** Roll specific dices for Vampire The Masquerade (VTM). Returns the total number of successes, the result for each dice (normal & hunger) and the evaluation for a "possible bestial failure", a "full bestial failure" or a "messy critical".  
- **Usage:**
```
      !vtm [Dice pool] [hunger]
      !vtm 6 2
```
- **Permissions**:  Everyone.
---