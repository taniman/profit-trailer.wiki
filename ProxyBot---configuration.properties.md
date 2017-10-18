# Configuration Properties - A list of global proxy configurations

How should the proxy create sell orders 
Defaults will keep coins on order book if the order cannot be filled completely  
`sell_fillOrKill = false`  
`sell_immediateOrCancel = true`  

How should the proxy create buy orders
Defaults will keep coins on order book if the order cannot be filled completely  
`buy_fillOrKill = false`  
`buy_immediateOrCancel = true`  

If the available balance of a coin is worth less than 0.00015 we return 0. 
This allows ProxyBot to make new buys for that coin  
`hideDust = true`

Use test mode to setup and test new settings without actually buying/selling your coins  
All sell and buy orders are logged in the console instead of actually send to poloniex.  
This option is NOT to paper trade. The bot does not do paper trading
`testMode = true`  