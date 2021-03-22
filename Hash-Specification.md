This document describes how we currently hash data and harden it using Chainkit. It describes the current differences, and how we intend to unify it in all integrations going forward.

Table of Contents
* Logstash to ELK Messages
* Splunk to Splunk Messages
* Description of Message Fields
* Splunk Hashing Description
* Oneshot Mode/Export Mode
* Blocking Mode
* QRadar Format
* Normalization Algorithm
* Range Appending Algorithm
* Things to do

# Logstash to ELK Messages (Individual)

`{`\
    `@timestamp: 2020-10-16T01:24:33.083Z`\
    `@version: 1`\
    `assetId: 6265766886241071153`\
    `hash: 2a03d663eaa6f6556bb5a2ac34b7433beaac6c7d2e982bd5bcd9941eef44dd0f`\
    `host: localhost`\
    `message: hello world`\
    `port: 60733`\
    `uuid: c19019fe-af24-456c-bd64-639898aa766b`\
    `verified: true`\
`}`\

