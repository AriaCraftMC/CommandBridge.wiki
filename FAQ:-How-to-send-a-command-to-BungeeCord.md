Compatable: v1.2-x  
***
Here's what you need to do:  
1. Remember: Players without permission OR not open `enable-player-command` in configuration cannot send any command to any other server through this plugin.  
2. When you need to execute a command on BungeeCord instance through a Spigot plugin(such as AuthMe, AntiCheat, etc.), you can use the following command in the plugin's command section:
```
/sendcmd alert helloworld
``` 
NOTE: You should set the password in the Spigot `plugin/CommandBridge/config.yml` file as same as you'd set in the BungeeCord `plugin/CommandBridge/config.yml` file  
_If you are using "MessageQueue" mode, dependency [MQEasy](https://www.spigotmc.org/resources/mqeasy-messaging-api-1-8-1-17-x.95415/) was required._

Use AuthMe as an example:
```yaml
...
Security:
  ...
  tempban:
    ...
    enableTempban: true
    maxLoginTries: 5
    customCommand: '/sendcmd tempban %player% 1d'
```
This will execute`/tempban %player% 1d`on BungeeCord instance when a player enter the wrong password for 5 times.  