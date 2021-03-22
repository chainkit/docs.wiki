This document describes the implementation of a Sentinel Integration, very similar to our Splunk 
use case.

* [Overview](https://github.com/chainkit/docs/wiki/Sentinel-Plugin-Scope#overview)
* [Product Dos and Don'ts](https://github.com/chainkit/docs/wiki/Sentinel-Plugin-Scope#product-dos-and-donts)
* [Implementation Questions](https://github.com/chainkit/docs/wiki/Sentinel-Plugin-Scope#implementation-questions)
* [Customer Requirements](https://github.com/chainkit/docs/wiki/Sentinel-Plugin-Scope#customer-requirements)

# Overview
Azure Sentinel is basically: Connectors+Event Collection+Analytics. It’s a drop-in Microsoft replacement for Splunk.
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/SentinelPlugin-overview.png)

# Product Dos and Don'ts
Sentinel isn’t meant to be opened up. It ingests data, but does not allow us to query from it. Here is how our product matrix looks like, from a very high level point of view.

![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/SentinelPlugin-dosdonts.png)

The REDs are the territory we do not want to get into, until things change with Microsoft. YELLOW, we can deal with it. GREEN is all us just us.

For the YELLOW, we use an Activity Logs - API in Azure to fetch data, like we do in Splunk. For closed-loop integrations, otherwise, Sentinel does not seem to expose a Query API at all. Here is a sample Huginn Connector as an example that we could build on.



# Implementation Questions
* What’s our first customer in Azure Sentinel look like?
* What is their Data Source? Is it YELLOW, GREEN or RED?
* How much Data per Minute/Second/Hour?
* Dashboarding is all Sentinel. Can we do a PoC with that as well on our Data?


# Logstash and Futures
Microsoft’s Sentinel Team just published an Insider Threat update which we can add value to in a future release. But notice this important point mentioned! 🙂

Logstash: A new plug-in enables you to use Azure Sentinel as the output for Logstash, an open source data processing pipeline.

## Customer Requirements
The APAC team has a potential customer that is currently running a Splunk environment.  Several months ago, they announced that they were planning to migrate to a Sentinel platform due to rising costs of the Splunk environment.  The customer has been conducting a proof of concept for approximately 3 weeks now.  They are ingesting a small amount of data (10GB/day) and expect to wrap up their PoC by October 1st and run in full production 1 Jan 2021.

The customer is Mediacorp, the equivalent of Time Warner in the US.  The Mediacorp empire owns all of the state run television and radio stations along with all major English, Chinese, Tamil and Malay language newspapers and publications.  They are part of Temasek Holdings, Singapore’s holding company who also have investments in the major Critical Information Infrastructure CII companies like telcos (SingTel, StarHub, M1), SMRT subway and bus, Taxi operator, Singapore Airlines and other public utilities, Port of Singapore Authority, Banking (DBS, Postbank), Grocery chain NTUC and Insurance NTUC Income and other


