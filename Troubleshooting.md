# How to get the logs by installing `bunyan` npm package

In case things go the unexpected way, or you are asked by someone to provide logs of your bot in the issues area, kindly install bunyan through npm, using the following command: 

`npm install -g bunyan`

and once its completed, execute the following command in order to have the 1000 latest lines of the logfile, shown:

`docker logs binance-bot --tail=1000 | bunyan`

If you want to get specific symbol's log, then use following command:

`docker logs binance-bot -f --tail=1000 | bunyan -c 'this.symbol === "BTCUPUSDT"'`

Or if you want to get specific symbol's step log, then you can use following command:

`docker logs binance-bot -f --tail=1000 | bunyan -c 'this.symbol === "BTCUPUSDT" && this.stepName === "determine-action"'`

For the step name, you can find from https://github.com/chrisleekr/binance-trading-bot/blob/master/app/jobs/trailingTrade.js#L42

Pasting the output at an issue reply, will give useful information regarding your container and will probably be the only step needed in order to identify the cause of the issue.

# How to disable local tunnel

The local tunnel is a good way to expose your bot to the public; thus, you can access your frontend everywhere.

Learn more about the local tunnel in the official package - https://github.com/localtunnel/localtunnel

However, due to an unexpected issue with the local tunnel or you may not want to expose the bot to the public, then you can disable by updating the environment parameter, which you can find in this file. - https://github.com/chrisleekr/binance-trading-bot/blob/master/config/custom-environment-variables.json#L41

Follow below steps to disable the local tunnel:

1. Update `.env` file
```text
BINANCE_LOCAL_TUNNEL_ENABLED=false
BINANCE_LOCAL_TUNNEL_SUBDOMAIN=default
```

2. Restart docker container
```bash
$ docker-compose -f docker-compose.server.yml up -d 
```



# Slack integration

The bot notifies buy/sell actions to the Slack channel if you configure, which give you the notification when the action is executed.

You can learn how to create incoming webhooks for Slack on their official website - https://slack.com/intl/en-au/help/articles/115005265063-Incoming-webhooks-for-Slack

Once you create the incoming webhooks, then you will get the webhook URL. 


1. Update `.env` file
```text
BINANCE_SLACK_WEBHOOK_URL=<Webhook URL>
BINANCE_SLACK_CHANNEL="#binance"
BINANCE_SLACK_USERNAME=Chris
```

2. Restart docker container
```bash
$ docker-compose -f docker-compose.server.yml up -d 
```


# How to get API from Binance
TBC

# Alpine's APKINDEX.tar.gz temporary error (try again later)
Edit Dockerfile

Add
```text
RUN echo -e "http://nl.alpinelinux.org/alpine/v3.11/main\nhttp://nl.alpinelinux.org/alpine/v3.11/community" > /etc/apk/repositories
```
Before
```text
RUN apk add --no-cache make gcc g++ python
```