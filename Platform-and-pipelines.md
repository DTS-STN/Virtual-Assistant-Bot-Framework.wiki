
# Azure Bot Services

## Development Environments

- Ensure access to Azure via SSO
- Ensure access to `virtual-assistant-dev` group (can be provided by any Admin)

### Resource groups

The intention for all VA Bot developers is to be included in the `virtual-assistant-dev`
[Virtual Assistant Dev](https://portal.azure.com/#@014gc.onmicrosoft.com/resource/subscriptions/19bddd49-8e73-4699-930d-74baa7e5751e/resourceGroups/virtual-assistant-dev) Resource Group.

### Language Understanding

Each Bot uses the same Language Understanding resource which in Development, which is synced to [LUIS](https://www.luis.ai/applications "Go to LUIS.ai") using the EsDBDEDCSub Azure subscription. Users with access to the subscription should have access to the LUIS language tools. LUIS can be trained to handle differently named intents.

- Create options: `Authoring`
- Subscription: `EsDBDMDEDCSub`
- Resource Group: `virtual-assitant-dev`
- Name: `DEDC-bot-framework-prototypes`
- Region: `West US`
- Authoring Tier: `Free`

### Azure Bot service

*Note: Please allow 30 minutes for changes to bot settings to be reflected in all regions.*

The Azure Bot resource is an update from the Web App Bot/Bot Channels Registration which makes it easier for developers to get started using the Bot Framework Composer bot development tool. Instead of creating resources such as a web app during bot creation, resources are created using Bot Framework Composer which offers more flexibility in what resources are deployed. Composer provides a visual design canvas that makes bot development easier.

#### Direct Line

#### Test Bot on Dev

### Key vault

[bdmDevDPSKeyVault](https://portal.azure.com/#@014gc.onmicrosoft.com/resource/subscriptions/19bddd49-8e73-4699-930d-74baa7e5751e/resourceGroups/ESdCDPSBDMDepot/providers/Microsoft.KeyVault/vaults/bdmDevDPSKeyVault/overview)

## Azure-cli

Azure Resource Management (ARM)

The following is a consolidated list of the commands that fit the current Azure CLI design:
`az {command group} {?sub-command-group} {operation} {parameters}`

`az resource`: Improve the examples of the resource module
`az policy assignment list`: Support listing policy assignments at Management Group scope
`az deployment group`: Get info about deployment groups
`az policy assignment create`: Add a description to the --location parameter
`az group deployment create`: Add parameter --aux-tenants to support cross tenants.

---

## Trouble-shooting

- It can take several minutes for keys to be synced after a component is created.  Try refreshing a few times.

# TeamCity

We deploy our bots to the K8S cluster, and we use TeamCity to build and deploy to team city. The platform team will be needed to 

Our Bots leverages GitHub actions and [TeamCity Pipelines](https://teamcity.dts-stn.com/project/DecdBots?mode=builds#all-projects 'TeamCity Login') for performing pre-merge regression testing. On PR creation or update, the Pipelines will run the entire API test collection, as well as the integration tests. The GitHub action will run testing and build docker container for application.

#### Helm

[TeamCity](https://teamcity.dts-stn.com/ 'TeamCity Login') uses helm tool to deploy the container image to k8s cluster.

See configurations at:

- `/helm`
- `/helmfile`

#### Terraform

[Terraform](https://www.terraform.io/intro/index.html 'Terraform intro') is an infrastructure as code (IaC) tool that allows you to build, change, and version infrastructure safely and efficiently.

OAS Unblock bot [Terraform is configured here](https://teamcity.dts-stn.com/buildConfiguration/OasUnlockBot_Terraform_TerraformOasUnblockBot?#all-projects 'Unblock Bot Terraform profile').

The configurations are held in `/terraform/azure`.
