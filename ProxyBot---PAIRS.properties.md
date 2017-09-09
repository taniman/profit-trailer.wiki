# PAIRS Configuration and more
All properties starting with ALL_ can also be defined as coinpair_ 
Example ALL_trading_enabled = true or BTC_ETH_trading_enabled = true  
A coin pair setting takes priority over ALL_ settings  
Most options can be turned off by indicated false or setting a value of 0


## All configuration that can enhance GB
ProxyBot will only buy coins if the buy cost will not let your balance go below specified amount
`ALL_min_buy_balance = 0.2`  

Enable DCA for all pairs with a balance. Will use strategy defined in DCA.properties  
`ALL_DCA_enabled = false`  

Turn on to sell all of your coins with a balance for current market prices  
`ALL_panic_sell_enabled = false`  

Turn on sell only mode for all your coins. No new buys are accepted. You may only sell  
`ALL_sell_only_mode = false`  

Turn on sell only mode if BTC price drops x amount (Uses 24h change price)    
You will recieve a telegram message to inform you of this   
`ALL_btc_price_drop_trigger = 4`  

Turn off sell only mode if it was activated by price drop and BTC price recovers a bit to x% amount (Uses 24h change price)    
You will recieve a telegram message to inform you of this  
`ALL_btc_price_drop_recover_trigger = 1`
  
Turn on sell only mode if BTC price rises x% amount (Uses 24h change price)  
You will recieve a telegram message to inform you of this   
`ALL_btc_price_rise_trigger = 5`  

Turn off sell only mode if it was activated by price rise and BTC price goes back down to x% amount (Uses 24h change price)  
You will recieve a telegram message to inform you of this  
`ALL_btc_price_rise_recover_trigger = 2`  

Turn on sell only mode if we got x consecutive buys and no sells in between (market is going down)  
You will recieve a telegram message to inform you of this  
`ALL_consecutive_buy_trigger = 5`  

turn off sell only mode if we got x consecutive sells with no buys in between (market is recovering)  
You will recieve a telegram message to inform you of this    
`ALL_consecutive_sell_trigger = 3`



## All configuration that have no effect on GB and are used by standalone proxy bot
Define the market we are trading (Currently only BTC market)   
`MARKET = BTC`  

Enable trading (buying and selling, orders) using defined strategies for all pairs
`ALL_trading_enabled = true`  

Enable watch mode for all pairs. You running pairs/ pending orders and balance will be displayed in monitoring page  
`ALL_watch_only_mode = false`  

The default strategy to use to make buys  
`ALL_buy_strategy = LOWBB`  

The default strategy buy value. Meaning what triggers a buy  
`ALL_buy_value = 80`  

The default strategy to use to sell  
`ALL_sell_strategy = GAIN`  

The strategy sell value. Meaning what triggers a sell.  
For GAIN it is plain profit %  
For HIGHB it is. The usual way. HIGHBB 0 is on top of the top line. HIGHBB50 is middle line  
`ALL_sell_value = 1`  

Min/Max amount in BTC we will use to buy  
`ALL_max_cost = 0.002`  

ProxyBot will only buy coins with a minimum volume of specified amount.  
If you like to trade low volume coins. keep the value low  
`ALL_min_buy_volume = 500`  

ProxyBot will only buy coins if the buy cost will not let your balance go below specified amount
`ALL_min_buy_balance = 0.2`  

Used by BB strategy to not sell without profit  
`ALL_min_profit = 1`  

Use to define what PAIRS you want the ProxyBot to use for trading.   
List all pairs you want separated by comma or specify ALL to trade all pairs in your market   
`ALL_enabled_pairs= ALL`  

Use with gain strategy to try and maximize your profit.  
In short works like a trailing profit, but will not sell at a loss. More detail in examples below  
`ALL_trailing_profit = 1`  

Enable DCA for all pairs with a balance. Will use strategy defined in DCA.properties  
`ALL_DCA_enabled = false`  

Turn on to sell all of your coins with a balance for current market prices  
`ALL_panic_sell_enabled = false`  

Turn on sell only mode for all your coins. No new buys are accepted. You may only sell  
`ALL_sell_only_mode = false`  

Turn on sell only mode if BTC price drops x amount (Uses 24h change price)     
You will recieve a telegram message to inform you of this  
`ALL_btc_price_drop_trigger = 4`  

Turn off sell only mode if it was activated by price drop and BTC price recovers a bit to x% amount (Uses 24h change price)    
You will recieve a telegram message to inform you of this  
`ALL_btc_price_drop_recover_trigger = 1`
  
Turn on sell only mode if BTC price rises x% amount (Uses 24h change price)   
You will recieve a telegram message to inform you of this  
`ALL_btc_price_rise_trigger = 5`  

Turn off sell only mode if it was activated by price rise and BTC price goes back down to x% amount (Uses 24h change price)  
You will recieve a telegram message to inform you of this  
`ALL_btc_price_rise_recover_trigger = 2`  

Turn on sell only mode if we got x consecutive buys and no sells in between (market is going down)  
You will recieve a telegram message to inform you of this  
`ALL_consecutive_buy_trigger = 5`  

turn off sell only mode if we got x consecutive sells with no buys in between (market is recovering)  
You will recieve a telegram message to inform you of this  
`ALL_consecutive_sell_trigger = 3`  

If x amount of time in minutes has passed since we bought a coin, create a pending order for that pair  
This enables the bot to buy this pair again  
`ALL_pending_order_wait_time = 360`  

Cancel pending order for specified coin if avg profit reaches specified amount  
`ALL_combined_cancel_pending_trigger = 0`  

Specifiy the bought price for a coin. Sometimes the bot it not able to determine the correct bought price.  
This allows us to set it manually. This setting only works if bot could not determine the price  
`BTC_XRP_bought_price = 0.00004943`  

Enables or Disables DCA for specified coin  
If ALL_DCA_enabled is true this will disable DCA only for this coin  
`BTC_SYS_DCA_enabled = false`  

Enable or Disable trading for specified coin  
If ALL_trading_enabled is true this setting will disable trading only for this coin  
`BTC_SC_trading_enabled=false`  

Set sell value for the specified coin to specified amount  
If ALL_sell_value is specified, this setting will override it  
`BTC_SC_sell_value = 0.4`

# Examples
Coming up