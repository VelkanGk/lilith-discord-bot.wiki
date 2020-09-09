
---
# SUUUUPER USEFUL VIDEO ABOUT BOT CONFIGURATIONS [CLICK HERE](https://www.youtube.com/watch?v=D5F0zOdiHU8).
Don't forget to add your bot token in `config/config.js`


---

If you don't like videos, try following this steps
---

- Create a server, for example on heroku as described in this [video](https://www.youtube.com/watch?v=D5F0zOdiHU8).
- Install `node.js` on the server. Install instructions for different operating systems can be found on the official [node.js website](https://nodejs.org/en/download/).
- Clone this repository on the server.
- Then you need to initialize the directory with these commands:
    ```
    > npm init
    > npm install discord.js
    ```
- Then create a new application (aka bot) on the discord [developer portal](https://discordapp.com/developers/applications).
- Under the 'bot' menu you should find a 'token' - it's normally hidden and should always stay a secret. You'll need that token later. (<b>Never share your token!</b>)
- After you created the application on the discord developer website, invite it to your server by following [this guide](https://discordjs.guide/preparations/adding-your-bot-to-servers.html#bot-invite-links).
- Configure the bot by copying the file `config.example.json` in the config directory to `config.json`.
- Insert the secret token for the bot you created from discord developer portal in the `config.json` file.
- After that you just need to start the application.
    ```
    > node index.js
    ```
- Your bot should now appear as online in your server.