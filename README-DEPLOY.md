# Wee247 Minecraft AFK Bot

This project runs the Minecraft bot and its dashboard in one persistent Node.js web service. Closing your browser does not stop the server process.

## Deploy on Render

1. Push the contents of this folder to a GitHub repository.
2. In Render, choose **New + → Blueprint** and select that repository (or create a Web Service with the same commands).
3. The included `render.yaml` uses a paid Starter web service. A free Render web service can sleep when idle and is not suitable for guaranteed 24/7 AFK operation.
4. Set the required environment variables in Render:
   - `MC_HOST`: your Minecraft server hostname (without `https://`)
   - `MC_PORT`: your Minecraft server port
   - `MC_VERSION`: server version, e.g. `1.26.3`
   - `BOT_PASSWORD`: only if the Minecraft account/server authentication requires it
   - `BOT_USERNAME` is already set to `Wee247`
5. Deploy. Open the Render service URL for the dashboard. `/logs` shows the logs and `/health` reports the bot state.

## Important

- The bot's automated promotional/chat-message feature is disabled. The chat-response module is also disabled.
- The bot username is set to `Wee247`. If that Minecraft username is unavailable or not permitted by the server, change `BOT_USERNAME` to an available account name.
- Do not commit real account passwords or secrets to a public GitHub repository. Use Render environment variables.
- Vercel Functions are not a persistent process host. Deploy this Node.js service to Render (or another always-on Node.js host) for the bot to keep running after the dashboard tab is closed.
