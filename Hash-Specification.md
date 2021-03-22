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

```
{ 
   @timestamp: 2020-10-16T01:24:33.083Z
   @version: 1
   assetId: 6265766886241071153
   hash: 2a03d663eaa6f6556bb5a2ac34b7433beaac6c7d2e982bd5bcd9941eef44dd0f
   host: localhost
   message: hello world
   port: 60733
   uuid: c19019fe-af24-456c-bd64-639898aa766b
   verified: true
}
```

# Splunk to Splunk Messages (Batched)

```
{ 
   _time: 2020-10-13T23:07:44.977137-0700
   assetId: 6288434214814227861
   earliest_time: 2020-10-13T22:45:00
   export_logs: no_space
   hash: a69f52a6075f6cb405d81f93764786882a5f81f8332f2ba1b520b5328d2489c1
   input_source: svr_reg01
   latest_time: 2020-10-13T22:55:00
   query: search index="servers"
   running_script: 2020-10-13T23:07:44.977137-0700
   verified: true
}
```

# Description of Message Fields

# Splunk Hashing Description

Hash string of json or xml

## Oneshot Mode/Export Mode
We export all logs. Then, we read event by event and store/sort all events in the list. Convert this list to String and hash it.

## Blocking Mode
Export this xml at once. Convert XML to String and hash it.

## QRadar Format

## Normalization Algorithm

1. Conversion to normalized message
1. Remove fields that generated: assetId, hash, start_time, end_time, verified, uuid
1. If Registering, add uuid
1. Convert normalized message to JSON, with sorted keys
1. Hash the JSON
1. Append the Hash, AssetId, other details to original message format.

## Range Appending Algorithm

1. Get query for fetching between time range
1. Get start and end time
1. Get messages from start -> end
1. Normalize each message as above, without UUID
1. Till end of iteration, add normalized message to hash.

## TODOs

1. Ensure all systems are logically unified: ELK, Splunk, QRadar.
1. The current problem is that all fields are not unified so we cannot easily move to another system.
1. All fields need to be the same format and have the same fields in all systems. We need an interchange event format.
1. The format should be JSON so that we can parse/debug data easier.
1. Add a field for the hash algorithm. If unspecified, we use SHA-256. In the future, we support strong hash algorithms. E.g.: HMAC-SHA256 (with key from user), SHA3, SHA5, ssdeep (fuzzy hashing)
1. Ensure we do UUID based stamping so that we can avoid replays


