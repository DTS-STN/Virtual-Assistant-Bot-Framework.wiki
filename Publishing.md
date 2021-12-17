# Tools

## Context

DECD use of MS Bot Framework deepnds on the SRE team support of Azure and a handful of orchestration tools. DEDC team members have partial management access, but require SRE for certain resource creation alongside Teamcity admin.

| Tool | Description |
| --- | --- |
| Azure | Azure is the cloud-computing service maintained by DTS team. Bot Developers are provisioned resources to use and configure as needed.  |
| Git | Git actions are used to trigger pipeline events |
| Helm | Helm is the configuration file for building bots to the Azure K8S cluster. |
| TeamCity | Is a pipeline testing and build tool enabled by platform team, used in both Bot fron-end and back-end application builds.   |
| Terraform | Interfaces between TeamCity and ARM (Azure Resource Manager). |
| Traefik | DNS manager for custom app domains |

## Azure

### Dev environments

#### Resource Groups

Access to Azure is provisioned by your Government of Canada email using Active Directory SSO

All VA Bot developers will use [virtual-assistant-dev](https://portal.azure.com/#@014gc.onmicrosoft.com/resource/subscriptions/19bddd49-8e73-4699-930d-74baa7e5751e/resourceGroups/virtual-assistant-dev) Resource Group. This is provision by Azure Resource Management (ARM).

##### Keyvault

Keys are stored in the Azure key vault: [bot-secrets-ccfyp2](https://portal.azure.com/#@014gc.onmicrosoft.com/asset/Microsoft_Azure_KeyVault/KeyVault/subscriptions/19bddd49-8e73-4699-930d-74baa7e5751e/resourceGroups/virtual-assistant-dev/providers/Microsoft.KeyVault/vaults/bot-secrets-ccfyp2)

##### Request new Resource

Resources can only be created by Admins. The process to request a new resource is the following:

1. Submit JIRA ticket as a dependency for your deployments assigned to PO (Farwa), tag an Admin (Les or Bing)
2. Include resource request (eg: database, bot service, etc) and specific details if known
3. Tag Admin and link to the JIRA ticket in Slack channel virtualassitant-developers

#### Azure Bots

Azure Bots are the published back-end of a bot application.

##### Create an Azure Bot

In Azure Resource Group virtual-assistant-dev, complete the following steps:
- Create a resource
- Filter by Azure Bot
- Select Create Azure Bot
- Bot Handle name convention: your-bot-name-bdm-dev
- Subscription: EsDBDMDECDSub
- Resource Group: virtual-assistant-dev
- Type of App: Multi-tenant
- Create New Microsoft App ID: yes
- Click blue Create button

##### Direct Line

##### Test Bot on Dev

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
