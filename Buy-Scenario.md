The bot will continuously monitor the coin based on the grid trade configuration.

For grid trade #1, the bot will place a STOP-LOSS-LIMIT order to buy when the current price reaches the lowest price. If the current price continuously falls, then the bot will cancel the previous order and re-place the new STOP-LOSS-LIMIT order with the new price.

After grid trade #1, the bot will monitor the COIN based on the last buy price.

- The bot will not place a buy order of the grid trade #1 if has enough coin (typically over $10 worth) to sell when reaches the trigger price for selling.
- The bot will remove the last buy price if the estimated value is less than the last buy price removal threshold.

## Buy Scenario

Let say, if the buy grid trade configurations are set as below:

- Number of grids: 2
- Grids
  | No# | Trigger Percentage  | Stop Price Percentage | Limit price percentage | USDT |
  | --- | ------------------- | --------------------- | ---------------------- | ---- |
  | 1   | 1                   | 1.05                  | 1.051                  | 50   |
  | 2   | 0.8                 | 1.03                  | 1.031                  | 100  |

To make it easier to understand, I will use `$` as a USDT symbol. For the simple calculation, I do not take an account for the commission. In real trading, the quantity may be different.

Your 1st grid trading for buying is configured as below:

- Grid No#: 1
- Trigger percentage: 1
- Stop percentage: 1.05 (5.00%)
- Limit percentage: 1.051 (5.10%)
- Max purchase amount: $50

And the market is as below:

- Current price: $105
- Lowest price: $100
- Trigger price: $100

When the current price is falling to the lowest price ($100) and lower than ATH(All-Time High) restricted price if enabled, the bot will place new STOP-LOSS-LIMIT order for buying.

- Stop price: $100 * 1.05 = $105
- Limit price: $100 * 1.051 = $105.1
- Quantity: 0.47573

Let's assume the market changes as below:

- Current price: $95

Then the bot will follow the price fall and place new STOP-LOSS-LIMIT order as below:

- Stop price: $95 * 1.05 = $99.75
- Limit price: $95 * 1.051 = $99.845
- Quantity: 0.5

Let's assume the market changes as below:

- Current price: $100

Then the bot will execute 1st purchase for the coin. The last buy price will be recorded as `$99.845`. The purchased quantity will be `0.5`.

Once the coin is purchased, the bot will start monitoring the sell signal and at the same time, monitor the next grid trading for buying.

Your 2nd grid trading for buying is configured as below:

- Grid#: 2
- Current last buy price: $99.845
- Trigger percentage: 0.8 (20%)
- Stop percentage: 1.03 (3.00%)
- Limit percentage: 1.031 (3.10%)
- Max purchase amount: $100

And if the current price is continuously falling to `$79.876` (20% lower), then the bot will place new STOP-LOSS-LIMIT order for the 2nd grid trading for the coin.

Let's assume the market changes as below:

- Current price: $75

Then the bot will follow the price fall and place new STOP-LOSS-LIMT order as below:

- Stop price: $75 * 1.03 = $77.25
- Limit price: $75 * 1.031 = $77.325
- Quantity: 1.29

Let's assume the market changes as below:

- Current price: $78

Then the bot will execute 2nd purchase for the coin. The last buy price will be automatically re-calculated as below:

- Final last buy price: ($50 + $100)/(0.5 COIN + 1.29 COIN) = $83.80

## Configuration in-depth

### Minimum purchase amount

When the quote asset is less than the minimum purchase amount, the bot will not place an order.

### Maximum purchase amount

When the quote asset has more than the configured maximum purchase amount, the bot will place an order with the maximum purchase amount.

For example, if you configure the maximum purchase amount for `100 USDT`, the bot will place an order with `100 USDT` if you have more than `100 USDT`. 

But if you have a quote asset between the minimum purchase amount and the maximum purchase amount, the bot will place an order with an available balance.

For example, if you configure the minimum purchase amount to be `40 USDT`, the maximum purchase amount to be `100 USDT` and you have `55 USDT`, then the bot will place an order with `55 USDT`

### Last buy price removal threshold

Binance has a specific amount that allows placing an order. For example, `BTCUSDT` symbol has the minimum notional value of `10 USDT`. If your base asset does not worth `10 USDT`, then Binance will reject the order.

In some cases, you purchase a minimum notional value worth of the coin like buying exact `10 USDT`. If you configure the last buy price removal threshold as `10 USDT`, then the bot will remove the last buy price record and start monitoring the buy signal. After some period later, the price may go up and but the bot already remove the last buy price record; hence, you lost the chance of selling the coin via the bot.

To prevent this case, the bot is allowing the trader to set the last buy price removal threshold. If you configure to be like `5 USDT` with the above-mentioned case, the bot will not remove the last buy price until the coin is worth less than `5 USDT`.

### Buy restriction with All-Time High

If you enable this option, the bot will not place an order if the current price is higher than the restricted price.

The bot is retrieving the ATH price based on your configuration. For example, if you set the `15m` interval and the `30` limit, then the bot will retrieve 30 candles with a 15m interval and calculate the highest price.

And the restriction price will be calculated based on your configuration `Restriction price percentage`. 

Let say, the highest price was `10000` and the restriction price percentage is `0.94`, then if the current price is higher than `9400`, then the bot will not place an order.

### TradingView

The bot is integrated with TradingView technical analysis page. 

If you enable to allow buy trigger when the recommendation is `Strong buy`, then the bot will only place an order when the recommendation is `Strong buy`. Same for the `Buy` option.

However, in some cases, the bot will ignore TradingView technical analysis such as:

- When there is an override data to place a buy order like placing a manual order
- When TradingView data is not available 
- When TradingView data is old based on the configuration `TradingView -> Use data only updated within`


It will only validate TradingView technical analysis such as:

- When there is no override data
- When TradingView data is valid
- When TradingView recommendation is `Strong buy` or `Buy` if allowed







