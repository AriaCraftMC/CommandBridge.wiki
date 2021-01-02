Compatable: v1.1-BETA  
***
Here's what you need to do:  
1. Remember: Players cannot send any command to BungeeCord through this plugin.  
2. When you need to execute a command on BungeeCord instance through a Spigot plugin(such as AuthMe, AntiCheat, etc.), you can use the following command in the plugin's command section:
```
/sendcmd %password% alert helloworld
``` 
NOTE: %password% replace for the password you'd set in the BungeeCord `plugin/CommandBridge/config.yml` file  

Use AuthMe as an example:
```yaml
...
Security:
  ...
  tempban:
    ...
    enableTempban: true
    maxLoginTries: 5
    customCommand: '/sendcmd PaSSWorD tempban %player% 1d'
```
This will execute`/tempban %player% 1d`on BungeeCord instance when a player enter the wrong password too many times.  
(`PaSSWorD`replace for the password you'd set in the BungeeCord `plugin/CommandBridge/config.yml` file)