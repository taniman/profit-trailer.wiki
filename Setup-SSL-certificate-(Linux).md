# Setting up an SSL certificate for your bot  

1. Follow this guide...  
   https://dzone.com/articles/spring-boot-secured-by-lets-encrypt

2. Put the following in application.properties with your settings  
   `server.ssl.key-store:/etc/letsencrypt/live/yourdomain/keystore.p12`  
   `server.ssl.key-store-password: yourpassword`  
   `server.ssl.key-password: yourpassword`  
   `server.ssl.keyStoreType: PKCS12`  
   `server.ssl.keyAlias: youralias`  

3. For people not wanting to go through the hassle, use at own risk! **Self Signed Certificate**  
   `server.ssl.key-store: classpath: poloniex.keystore`  
   `server.ssl.key-store-password: poloniex`  
   `server.ssl.key-password: poloniex`  