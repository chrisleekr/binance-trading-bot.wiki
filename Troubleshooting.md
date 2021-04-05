# Troubleshooting binance-trading-bot

- Add how to get the logs | bunyan install

In case things go the unexpected way, or you are asked by someone to provide logs of your bot in the issues area, kindly install bunyan through npm, using the following command: 

`npm install -g bunyan`

and once its completed, execute the following command in order to have the 1000 latest lines of the logfile, shown:

`docker logs binance-bot --tail=1000 | bunyan`

Pasting the output at an issue reply, will give useful information regarding your container and will probably be the only step needed in order to identify the cause of the issue.

- Disable tunnel?
- Slack integration