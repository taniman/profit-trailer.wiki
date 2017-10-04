# Dollar Cost Averaging (GB Double UP)
### You dont need GB for DCA to work, but you can combine the best of both worlds.

Enable or Disable DCA functionality.  
`enabled = true`  

Define max amount a single pair is allowed to use to double up.  
If set to 0 this option is ignored and there is no max cost.  
Example: you set max_cost = 0.01 and you bought 0.005 BTC. Because max_cost is 0.01 you are allowed to double up 1 time.   
`max_cost = 0`

Define max amount of times DCA is allowed to buy a pair.  
If set to 0 this option is ignored and there is no limit to amount of times DCA buys.  
`max_buy_times = 0`

The strategy to use to buy more coins.   
`buy_value` indicates the % above (or below if negative) the buy_strategy to execute the buy.   
`buy_trigger` indicates how much loss the coin should have *before* activating DCA on it.   
`buy_strategy = HIGHBB`  
`buy_value = 0`  
`buy_trigger = -4`  

The strategy to use to sell the coins (GAIN)  
`sell_strategy = GAIN`  
`sell_value = 0.6`  

The strategy to use to sell the coins (BB)  
sell trigger indicates how much profit the coin should have to even think about activating selling it.    
`sell_strategy = HIGHBB`  
`sell_value = 20`  
`sell_trigger = 0.6`  

# Examples usage
* Average down my coins if they have a loss of 6% or more and HIGHBB 0 is lower than the average buy price of my coin  
  `buy_strategy = HIGHBB`  
  `buy_value = 0`  
  `buy_trigger = -6`  

* Average down my coins if they have a loss of 2% or more and current price drops below lowbb -20  
  `buy_strategy = LOWBB`  
  `buy_value = -20`  
  `buy_trigger = -2`  

* Sell my average down coins if they reach a profit of 0.6%.  
  `sell_strategy = GAIN`  
  `sell_value = 0.0` 

* Sell my average down coins if price is higher than HIGHBB 35 and we have at least a profit of 0.6%  
  `sell_strategy = HIGHBB`  
  `sell_value = 35`  
  `sell_trigger = 0.6` 
