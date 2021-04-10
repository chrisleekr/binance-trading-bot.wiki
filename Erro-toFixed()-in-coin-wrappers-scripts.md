When I add symbols that involve the FIAT BRL the following error appears in several files that contain _toFixed(precision)_:

**_"Uncaught RangeError: toFixed() digits argument must be between 0 and 100."_**

The solution I found was to add "_Math.abs()_", for example:

`{(+baseAssetBalance.free).toFixed(Math.abs(precision))}`

I don't know if it interferes with anything, could someone help me in this correction?

Sorry my english, I'm using google translator.