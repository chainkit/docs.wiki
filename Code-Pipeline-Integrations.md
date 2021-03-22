# Table of Contents
* Introduction
* Deployment Architecture
* Identified Places for Chains of Custody
* Development Environment, including Git
* AWS Code Build + Dockerfile + Artifact
* AWS Code Deploy Artifact
* Docker Layer Hashes + ECR
* End to End Workflow Logs
* AWS Configuration during Deploy
* DB/Data Transactions
* Production Logs

# CodePipeline for Cloud - Introduction

Unnamed are advanced consultants who work with AWS and customers for integration points. This is in general how their Deployment Architecture works. We wish to find out where and how we can integrate with them.

# Deployment Architecture

Here is an example of a deployment, where we can look for places to integrate:
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/CodePipelineIntegrations-deploymentArchitecture.png)

# Identified Places for Chains of Custody

Here are the identified places for Chains of Custody:
## Development Environment, including Git Hashes
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/CodePipelineInteegration-devEnv.png)

## AWS Code Build + Dockerfile + Artifact
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/CodePipelineInteegration-AWScodeBuildDockerArtifact.png)

## AWS Code Deploy Artifact
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/CodePipelineInteegration-AWScodeDeployArtifact.png)

## Docker Layer Hashes + ECR
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/CodePipelineInteegration-DockerLayerHashes.png)

## End to End Workflow Logs
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/CodePipelineInteegration-End2EndworkflowLogs.png)

## AWS Configuration during Deploy
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/CodePipelineInteegration-AWSconfigDeploy.png)

## DB/Data Transactions
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/CodePipelineInteegration-DBdataTx.png)

## Production Logs
![](https://github.com/chainkit/docs/blob/jhansenc-images-CodePipelineIntegrations/CodePipelineInteegration-ProductionLogs.png)


