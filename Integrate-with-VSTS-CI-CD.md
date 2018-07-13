# Integrate with VSTS CI/CD

This repository provides sample powershell script to integrate with [VSTS Release Pipeline](https://docs.microsoft.com/en-us/vsts/pipelines/release/?view=vsts). 

[RunTool.ps1](https://github.com/pvmraghunandan/CosmosDbDeployment/blob/master/Source/CosmosDb.Deployment.Console/RunTool.ps1) accepts three parameters.

* Resource Group
* Cosmos Db Account Name
* Environment Name

The script follows convention to look for environment specific configuration settings under Content Folder and uses it as input to console (or) fallback to the default configuration if environment specific configuration is not available.