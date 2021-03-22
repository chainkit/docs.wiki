Splunk Plugin


Overall Flow
Input Configuration
How Plugin Works
How Plugin is Installed
How Plugin is Used


Overall Flow



Input Configuration



How Plugin Works



How Plugin is Installed

User gets a zip file and installs the  plugin.
User configures plugin in Splunk UI, enters their ChainKit Information
User tells plugin, listen for events on Index
Plugin is ready and hardening data to destination Index

How Plugin is meant to be Used in TCP mode

Plugin is configured to instead listen on TCP port 1234 than to messages on a Index/Query
User sends logs over TCP, destination is Splunk-Host:1234
The plugin now gets log messages, hardens them and sends it to Chainkit, and the hardened log message is seen on Splunk
