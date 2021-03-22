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