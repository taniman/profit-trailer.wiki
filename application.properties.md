# Application properties. The important stuff

Use to set the exchange you want the bot to connect to. Possible values (POLONIEX,BITTREX)  
`trading.exchange = BITTREX`

Use to change the monitoring page title (Browser tab text)  
`server.sitename = Polo BTC`  

Set a password to require login before allowing access to your monitoring page  
A cookie is then set that will stay on your machine for 7 days   
`server.password = MyServerPassword`

Set how many days of sell log history to show  
`trading.logHistory = 2`

The default ports that are used by ProxyBot  
If these are not set in the file, the values below will be used by default  
Change these values if you want to start a second instance of ProxyBot on the same machine  
Additionally you can also set server.additionalPort = 0 to disable this port  
server.port is always HTTPS  
`server.port = 443`  
`server.additionalPort = 8081`  

Set this to true to make use of the Premium features and ProxyBot standalone bot  
`server.botMode = false`  

Max amount of times the proxy will try to get a correct response from poloniex before giving up  
`connection.maxRetries = 6`  

This apiKey pair will do all the heavy lifting  
`default_apiKey = `  
`default_apiSecret =  `  

This apiKey will do the buying and selling and orders canceling stuff   
Dont use the same apiKey as default_apiKey to avoid nonce errors  
`apiKey1 = `  
`apiSecret1 = `  

The amount of time the proxy will block new buy orders to prevent double buys
`doubleBuyProtectionSeconds = 60`  

Set this to a higher number to fix persitent nonce errors. Probably GB put an extra 0 to your apiKey nonce    
`connection.nonceLength = 17`    


Set a timezone offset to fix the date/time displayed on the monitoring page  
**Important** Correct format `+hh:mm` or `-hh:mm`  
`server.timeZoneOffset = +02:00`