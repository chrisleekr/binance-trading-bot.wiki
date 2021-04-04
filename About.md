# About binance-trading-bot

This is an automated Binance trading bot with a single and simple strategy: buy low / sell high.

The bot uses the concept of trailing buy/sell order, which allows following prices when it fall or rise.

- The bot can monitor multiple symbols. Each symbol will be monitored per
  second.
- The bot is only tested and working with USDT pair in the FIAT market such as
  BTCUSDT, ETHUSDT. You can add more FIAT symbols like BUSD, AUD from the
  frontend. However, I didn't test in the live server. So use with your own
  risk.
- The bot is using MongoDB to provide a persistence database. However, it does
  not use the latest MongoDB to support Raspberry Pi 32bit. Used MongoDB version
  is 3.2.20, which is provided by
  [apcheamitru](https://hub.docker.com/r/apcheamitru/arm32v7-mongo).

### Frontend + WebSocket

React.js based frontend communicating via Web Socket:

- List monitoring coins with buy/sell signals/open orders
- View account balances
- Manage global/symbol settings
- Delete caches that are not monitored
- Link to public URL
- Support Add to Home Screen
