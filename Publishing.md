# Publishing Pipeline 

## Tools

| Tool | Description |
| --- | --- |
| Azure | Azure is the cloud-computing service maintained by DTS team. Bot Developers are provisioned resources to use and configure as needed.  |
| Helm | Helm is the configuration file for building bots to the Azure K8S cluster. |
| TeamCity | Is a pipeline testing and build tool enabled by platform team, used in both Bot fron-end and back-end application builds.   |

## Azure

### Ownership

- Azure is the cloud-computing service maintained by DTS team.
- Bot Developers are provisioned resources to use and configure as needed

#### DTS owners

- Eric Dube
- Ben Larabie

#### DEDC admins

- Bing Gao
- Les Lakewood

---

### Dev environments

#### Resource Groups

Access to Azure is provisioned by your Government of Canada email using Active Directory SSO

All VA Bot developers will use [virtual-assistant-dev](https://portal.azure.com/#@014gc.onmicrosoft.com/resource/subscriptions/19bddd49-8e73-4699-930d-74baa7e5751e/resourceGroups/virtual-assistant-dev) Resource Group. This is provision by Azure Resource Management (ARM).

##### Request new Resource

Resources can only be created by Admins. The process to request a new resource is the following:

1. Submit JIRA ticket as a dependency for your deployments assigned to PO (Farwa), tag an Admin (Les or Bing)
2. Include resource request (eg: database, bot service, etc) and specific details if known
3. Tag Admin and link to the JIRA ticket in Slack channel virtualassitant-developers

#### Azure Bot service

The Azure Bot resource is an update from the Web App Bot/Bot Channels Registration which makes it easier for developers to get started using the Bot Framework Composer bot development tool. Instead of creating resources such as a web app during bot creation, resources are created using Bot Framework Composer which offers more flexibility in what resources are deployed. 

##### Direct Line

##### Test Bot on Dev

##### Trouble-shooting

- Please **allow 30 minutes** for changes to bot settings to be reflected in all regions.

#### Language Understanding (LUIS)

Each Bot uses the same Language Understanding resource which in Development, which is synced to [LUIS](https://www.luis.ai/applications "Go to LUIS.ai") using the EsDBDEDCSub Azure subscription. 

- Create options: `Authoring`
- Subscription: `EsDBDMDEDCSub`
- Resource Group: `virtual-assitant-dev`
- Name: `DEDC-bot-framework-prototypes`
- Region: `West US`
- Authoring Tier: `Free`

##### API keys

API and App ID keys are found in the [LUIS resources](https://www.luis.ai/applications/2c2e1d3a-bbc2-4e3a-bee8-8c9ad54ecaaa/versions/0.1/manage/resources
) manager:

- bdm-dev-virtual-assistant-luis-endpoint-url
- bdm-dev-virtual-assistant-luis-endpoint-access-key-1
- bdm-dev-virtual-assistant-luis-endpoint-access-key-2
- bdm-dev-virtual-assistant-luis-app-id
- bdm-dev-virtual-assistant-luis-hostname

- bdm-dev-virtual-assistant-fr-luis-endpoint-url
- bdm-dev-virtual-assistant-fr-luis-endpoint-access-key-1
- bdm-dev-virtual-assistant-fr-luis-endpoint-access-key-2
- bdm-dev-virtual-assistant-fr-luis-app-id
- bdm-dev-virtual-assistant-fr-luis-hostname

#### Key vault



[bdmDevDPSKeyVault](https://portal.azure.com/#@014gc.onmicrosoft.com/resource/subscriptions/19bddd49-8e73-4699-930d-74baa7e5751e/resourceGroups/ESdCDPSBDMDepot/providers/Microsoft.KeyVault/vaults/bdmDevDPSKeyVault/overview)

---

### Production

Not in production yet

---

### Azure-cli

The following is a consolidated list of the commands that fit the current Azure CLI design:
`az {command group} {?sub-command-group} {operation} {parameters}`

`az resource`: Improve the examples of the resource module
`az policy assignment list`: Support listing policy assignments at Management Group scope
`az deployment group`: Get info about deployment groups
`az policy assignment create`: Add a description to the --location parameter
`az group deployment create`: Add parameter --aux-tenants to support cross tenants.



## Helm

[TeamCity](https://teamcity.dts-stn.com/ 'TeamCity Login') uses helm tool to deploy the container image to k8s cluster.

See configurations at:

- `/helm`
- `/helmfile`


## TeamCity

We deploy our bots to the K8S cluster, and we use TeamCity to build and deploy to team city. The platform team will be needed to set up TeamCity projects.

Our Bots leverages GitHub actions and [TeamCity Pipelines](https://teamcity.dts-stn.com/project/DecdBots?mode=builds#all-projects 'TeamCity Login') for performing pre-merge regression testing.

### Github actions

On PR creation or update, the Pipelines will run the entire API test collection, as well as the integration tests. 

The GitHub action will run testing and build docker container for application.

### Terraform

[Terraform](https://www.terraform.io/intro/index.html 'Terraform intro') is an infrastructure as code (IaC) tool that allows you to build, change, and version infrastructure safely and efficiently.

OAS Unblock bot [Terraform is configured here](https://teamcity.dts-stn.com/buildConfiguration/OasUnlockBot_Terraform_TerraformOasUnblockBot?#all-projects 'Unblock Bot Terraform profile').

The configurations are held in `/terraform/azure`.
