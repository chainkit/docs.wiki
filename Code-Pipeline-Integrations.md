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

We support CLI and API integration options for end-end DevSecOps pipelines.

# Deployment Architecture

A common deployment sample, where the Chainkit CLI can be added to register and verify each step to form links in a Chain of Custody:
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


