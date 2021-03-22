* Overall Flow
* Input Configuration
* How Plugin Works
* How Plugin is Installed
* How Plugin is Used


# Overall Flow
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/SplunkPlugin-flow.png)


# Input Configuration
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/SplunkPlugin-input.png)


# How Plugin Works
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/SplunkPlugin-how.png)


# How Plugin is Installed

1. User gets a zip file and installs the  plugin.
1. User configures plugin in Splunk UI, enters their ChainKit Information
1. User tells plugin, listen for events on Index
1. Plugin is ready and hardening data to destination Index

# How Plugin is meant to be Used in TCP mode

1. Plugin is configured to instead listen on TCP port 1234 than to messages on a Index/Query
1. User sends logs over TCP, destination is Splunk-Host:1234
1. The plugin now gets log messages, hardens them and sends it to Chainkit, and the hardened log message is seen on Splunk
