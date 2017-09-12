# Configuration Properties - A list of global proxy configurations

How should the proxy create sell orders 
Defaults will keep coins on order book if the order cannot be filled completely  
`sell_fillOrKill = false`  
`sell_immediateOrCancel = false`  

How should the proxy create buy orders
Defaults will keep coins on order book if the order cannot be filled completely  
`buy_fillOrKill = false`  
`buy_immediateOrCancel = false`  

Use to block all incoming buy requests  
Handy when you want the proxy bot to buy using fast BB and only let GB sell using StepGain   
`block_external_buy = false`  

Use to block all incoming sell requests  
`block_external_sell = false`  

Use hide orders to hide a specific order number from GB, so you can allow GB to conitnue trading on that currency.  
Go to poloniex and create a sell order for the bag you want to sell at the price to want to sell it.  
GB will start complaining about We didnt buy yet {orderNumber: 1234567}  
Put this orderNumber here. You can put multiple order numbers separated by a comma  
`hideOrders=000000001,000000002,000000003`

If the available balance of a coin is worth less than 0.00015 we return 0. 
This allows GB and ProxyBot to make new buys for that coin  
`hideDust = true`

Use test mode to setup and test new settings without actually buying/selling your coins  
All sell and buy orders are logged in the console instead of actually send to poloniex.  
`testMode = true`  