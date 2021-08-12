# How to deploy the solution building blocks.
## Pre-requisites
### Azure subscription
If you don't have an Azure subscription, [ create a free account](https://azure.microsoft.com/free/) before you begin.
### Visual Studio Code
To complete this quickstart, you need [Visual Studio Code](https://code.visualstudio.com/), with the [ Azure Resource Manager tools extension](https://marketplace.visualstudio.com/items?itemName=msazurermtools.azurerm-vscode-tools) installed. You also need either the [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/) or the [Azure PowerShell module](https://docs.microsoft.com/en-us/powershell/azure/new-azureps-module-az) installed and authenticated.
To validate the tools installation and configuration review the [Quickstart: Create ARM templates with Visual Studio Code](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/quickstart-create-templates-use-visual-studio-code?tabs=CLI)
## Deployment scripts
### Parameter Files
The deployment has the prerequisite of using an already existing [Azure Resource Group](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal#create-resource-groups). The rest of parameters are already defined in the parameters file D365MiddlewareDeploy.parameters.json, edit the parameter files and modify them as per your naming convention requirements.

### Deploy the template
Open the integrated Visual Studio Code terminal using the ctrl + ` key combination and use either the Azure CLI or Azure PowerShell module to deploy the template.
```
1. az login
2. az group create --name D365MiddlewareTest --location westeurope
3. az group deployment create -g D365MiddlewareTest --template-file D365MiddlewareDeploy.json --parameters D365MiddlewareDeploy.parameters.json
```
