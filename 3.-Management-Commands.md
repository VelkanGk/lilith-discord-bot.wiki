Here's a complete description of commands available in the bot.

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