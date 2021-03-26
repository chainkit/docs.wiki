* [Overall Flow](https://github.com/chainkit/docs/wiki/Splunk-Plugin#overall-flow)
* [Input Configuration](https://github.com/chainkit/docs/wiki/Splunk-Plugin#input-configuration)
* [How Plugin Works](https://github.com/chainkit/docs/wiki/Splunk-Plugin#how-plugin-works)
* [How Plugin is Installed](https://github.com/chainkit/docs/wiki/Splunk-Plugin#how-plugin-is-installed)
* [How Plugin is Used](https://github.com/chainkit/docs/wiki/Splunk-Plugin#how-plugin-is-meant-to-be-used-in-tcp-mode)


# Overall Flow
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/SplunkPlugin-flow.png)


# Input Configuration
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/SplunkPlugin-input.png)


# How Plugin Works
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/SplunkPlugin-how.png)


# How Plugin is Installed

1. Admin downloads Chainkit add-on from [SplunkBase](https://splunkbase.splunk.com/apps/#/search/chainkit/).
1. OR Admin downloads zip file from secure Chainkit subdomain and installs the add-on
1. Admin configures plugin in Splunk UI, enters their ChainKit Information
1. Admin tells plugin, listen for events on Index
1. Plugin is ready for User hardening of data to destination Index

# How Plugin is meant to be Used in TCP mode

1. Plugin is configured to instead listen on TCP port 1234 than to messages on a Index/Query
1. User sends logs over TCP, destination is Splunk-Host:1234
1. The plugin now gets log messages, hardens them and sends it to Chainkit, and the hardened log message is seen on Splunk
