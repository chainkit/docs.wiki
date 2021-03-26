This document describes the implementation of a Sentinel integration, very similar to Chainkit's Splunk 
integration.

* [Overview](https://github.com/chainkit/docs/wiki/Sentinel-Plugin-Scope#overview)
* [Product Dos and Don'ts](https://github.com/chainkit/docs/wiki/Sentinel-Plugin-Scope#product-dos-and-donts)
* [Capacity Planning Considerations](https://github.com/chainkit/docs/wiki/Sentinel-Plugin-Scope#capacity-planning-considerations)
* [Logstash and other futures](https://github.com/chainkit/docs/wiki/Sentinel-Plugin-Scope#logstash-and-futures)

# Overview
Azure Sentinel is basically: Connectors+Event Collection+Analytics. It’s a drop-in Microsoft replacement for Splunk.
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/SentinelPlugin-overview.png)

# Product Dos and Don'ts
Sentinel isn’t meant to be opened up. It ingests data, but does not allow plug-ins to query from it. Here is what Chainkit's current product matrix for Sentinel looks like, from a very high level:

![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/SentinelPlugin-dosdonts.png)

The REDs are not yet open to 3rd parties, until Microsoft change their support. YELLOW, are customization options. GREEN is supported by Chainkit today, out of the box.

For YELLOW, Chainkit uses the Activity Logs API in Azure to fetch data, as with Splunk. For closed-loop integrations, Sentinel does not yet seem to expose a Query API.


# Capacity Planning Considerations:
* What is your Data Source? Is it YELLOW, GREEN or RED?
* How much Data per Second/Minute/Hour?


# Logstash and Futures
Microsoft’s Sentinel Team published an [Insider Threat](https://techcommunity.microsoft.com/t5/azure-sentinel/aggregating-insider-risk-management-information-via-azure/ba-p/1743211) update which Chainkit plans to support in a future release. But notice this important point mentioned: 🙂

* Logstash: A new plug-in enables you to use [Azure Sentinel as the output for Logstash](https://docs.microsoft.com/en-us/azure/sentinel/connect-logstash), an open source data processing pipeline.