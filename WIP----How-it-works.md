This document is to describe how the bot is working in a detailed explanation for who can understand without understanding actual code.

Note that this document is valid from version 0.0.66 onwards.


The bot is consisting of two cronjobs that run every second (tick).

## Trailing Trade Indicator
This job is in charge of getting the latest indicators and cache them for the job `Trailing Trade`.
To avoid API limits, candles/open orders will retrieve for the specific symbol in each tick.

### Steps

1. Get global configuration
2. Get the next symbol to process
3. If the symbol is locked, it does not process, wait for the next tick
4. Lock the symbol
5. Get symbol configuration
6. Get account information 
  - Call Binance API `/v3/account`.
  - Save the account information to the cache
7. Get indicators for the symbol
  - Call Binance API `/v3/klines` for the symbol
  - Retrieve candles based on the configuration. i.e. BTCUSDT, 30m, 100
  - Get the lowest price from the candles 
8. Get open orders for the symbol
  - Call Binance API `/v3/openOrders` for the symbol
9. Save data to cache


## Trailing Trade

TBD