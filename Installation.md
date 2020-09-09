
- Create a server, for example on heroku as described in this [video](https://www.youtube.com/watch?v=D5F0zOdiHU8).
- Install `node.js` on the server. Install instructions for differente operating systems can be found on the official [node.js website](https://nodejs.org/en/download/).
- Clone this repository on the server.
- Then you need to initialize the directory with these commands:
    ```
    > npm init
    > npm install discord.js
    ```
- Then create a new application (aka bot) on the discord application [developer portal](https://discordapp.com/developers/applications).
- Under the 'bot' menu you should find a 'token' - it's normally hidden and should always stay a secret. You'll need that token later.
- After you created the application on the discord developer website, invite it to your server by following [this guide](https://discordjs.guide/preparations/adding-your-bot-to-servers.html#bot-invite-links).
- Configure the bot by copying the file `config.example.json` in the config directory to `config.json` and insert the secret token for the bot you created in discord developer portal in the new file.
- After that you just need to start the application you just configured.
    ```
    > node index.js
    ```
- Your bot should now appear as online in your server.