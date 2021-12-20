# Tools

DECD use of MS Bot Framework depends on the SRE team support of Azure and a handful of orchestration tools. DEDC team members have partial management access, but require SRE for certain resource creation alongside Teamcity admin.

| Tool | Description |
| --- | --- |
| Azure | Azure is the cloud-computing service maintained by DTS team. Bot Developers are provisioned resources to use and configure as needed.  |
| Git | Git actions are used to trigger pipeline events |
| Helm | Helm is the configuration file for building bots to the Azure K8S cluster. |
| TeamCity | Is a pipeline testing and build tool enabled by platform team, used in both Bot front-end and back-end application builds.   |
| Terraform | Interfaces between TeamCity and ARM (Azure Resource Manager). |
| Traefik | DNS manager for custom app domains |

## Azure

Access to Azure is provisioned by your Government of Canada email using Active Directory SSO

### Resource Groups

#### Development

During development bot share the common [virtual-assistant-dev](https://portal.azure.com/#@014gc.onmicrosoft.com/resource/subscriptions/19bddd49-8e73-4699-930d-74baa7e5751e/resourceGroups/virtual-assistant-dev) resource group.

### Request new Resource

Resources can only be created by Admins. The process to request a new resource is the following:

1. Submit JIRA ticket as a dependency for your deployments assigned to PO (Farwa), tag an Admin (Les or Bing)
2. Include resource request (eg: database, bot service, etc) and specific details if known
3. Tag Admin and link to the JIRA ticket in Slack channel virtualassitant-developers

### Key vault

#### Development

Development keys are stored the Azure key vault [bot-secrets-ccfyp2](https://portal.azure.com/#@014gc.onmicrosoft.com/asset/Microsoft_Azure_KeyVault/KeyVault/subscriptions/19bddd49-8e73-4699-930d-74baa7e5751e/resourceGroups/virtual-assistant-dev/providers/Microsoft.KeyVault/vaults/bot-secrets-ccfyp2) within the

### Azure Bots

#### Create an Azure Bot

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

#### Direct Line

#### Test Bot on Dev

---

### Azure-cli

The following is a consolidated list of the commands that fit the current Azure CLI design:

- `az {command group} {?sub-command-group} {operation} {parameters}`
- `az resource`: Improve the examples of the resource module
- `az policy assignment list`: Support listing policy assignments at Management Group scope
- `az deployment group`: Get info about deployment groups
- `az policy assignment create`: Add a description to the --location parameter
- `az group deployment create`: Add parameter --aux-tenants to support cross tenants.

## Github

On PR (Pull request) creation or update, DevOps Pipelines will run the entire API unit-test collection and integration tests.

The GitHub action runs testing and builds the docker container for bot backend.

## Helm

[TeamCity](https://teamcity.dts-stn.com/ 'TeamCity Login') uses helm tool to deploy the container image to k8s cluster.

### /helm

Each bot needs a directory with the following naming convention:
`/helm/charts/name-of-bot-bdm-dev` where `name-of-bot-bdm-dev` matches this bot's Azure Bot resource in the `virtual-assistant-dev` resource group.

See [oas-unblock-bot example](https://github.com/DTS-STN/oas-unblock-bot/tree/main/helm/charts/oas-unblock-bot-bdm-dev).

#### Charts

Edit `Charts.yaml` requires the following convention:

```yaml
apiVersion: v1
appVersion: "1.0"
description: Your Bot API
name: name-of-bot-bdm-dev
version: 0.0.1
```

### /helmfile

#### Bash script

#### Yaml config

The main heml orchestraion file contains the following details where

- [ ] TODO: name - where does this come from?
- chart, comes from /helm (see above)
- namespace is your kubernetes namespace (see below)
- values come from your overrides go template (see below)
- app label matches your Azure Bot in `virtual-assistant-dev`

```yaml
- name: nameofbotapi-{{ requiredEnv "BRANCH" }}
  chart: ../helm/charts/name-of-bot-bdm-dev
  namespace: name-of-bot-backend-{{ requiredEnv "BRANCH" }}
  values:
    - overrides/name-of-bot-bdm-dev-api.yaml.gotmpl
  labels:
      category: prototype
      app: name-of-bot-bdm-dev
      tier: api
  wait: false
  installed: true
  force: false
```

#### Overrides

The overrides directory contains file is Go template file, which amoung other configurations, has a list of Key Vault names and secrets. These need to contain your [key vault](#key-vaults) SECRET_LIST.

`/helmfile/overrides/name-of-bot-bdm-dev-api.yaml.gotmpl` where `name-of-bot-bdm-dev` matches this bot's Azure Bot resource in the `virtual-assistant-dev` resource group. See [oas-unblock-bot example](https://github.com/DTS-STN/oas-unblock-bot/tree/main/helmfile/overrides).

Example:

```go
- name: MicrosoftAppId
  valueFrom:
    secretKeyRef:
      name: name-of-bot-api-az-credentials
      key: bdm-dev-name-of-bot-appid
```

## Kubernetes

Kubernetes (k8s) is our orchestration tool maintained by the SRE team. Helm is...

- [ ] What's it do?
- [ ] Admins?
- [ ] Provisioning?
- [ ] Namespace?

### Namespace

#### Naming coventions


### kubectl

`kubectl get pods --namespace oas-ub-main`
`kubectl get pods --namespace oas-unblock-main`

## TeamCity

We deploy our bots to the K8S cluster, and we use TeamCity to build and deploy to team city. The platform team will be needed to set up TeamCity projects.

### Automated testing
Our Bots leverages GitHub actions and [TeamCity Pipelines](https://teamcity.dts-stn.com/project/DecdBots?mode=builds#all-projects 'TeamCity Login') for performing pre-merge regression testing.

### Create Bot in TeamCity

From [DECD Bots](https://teamcity.dts-stn.com/admin/editProject.html?projectId=DecdBots) Project, select [create subproject](https://teamcity.dts-stn.com/admin/createObjectMenu.html?projectId=DecdBots&showMode=createProjectMenu&autoExpand=&cameFromUrl=%2Fadmin%2FeditProject.html%3FprojectId%3DDecdBots).

#### Connecting to repo 

Create a link to your DTS-STN bot repo in GitHub by completing the following details:
  - Parent project: `DECD Bots`
  - Repository URL: `DTS-STN GitHub bot repo`
  - Username: 	`GitHub username`
  - Password / access token: `Your GitHub PAT (personal access token)`

#### Naming Build Configuration 

Once the connection is `verified`, a prompt will ask you to name your build configuration, follow the naming convention *Name of Bot BDM Dev*.

#### Create Build Configuration 

Manually create the following 4 build steps:

1.
- Name: `Build Docker Container`
- Type: `Docker`
- Docker: `build` 
- Dockerfile location: `Dockerfile.dev`

2.
- Name: `Log In To Azure`
- Type: `Command Line`
- Custom script: 

```bash
az login --service-principal -u %TEAMCITY_USER% -p %TEAMCITY_PASS% --tenant %env.TENANT-ID%
az account set -s %env.SUBSCRIPTION%
az acr login -n MTSContainers
```

3.
- Name: `Push Image to ACR`
- Type: `Docker`
- Docker: `push` 
- Remove image(s) after push: `yes`
- Image name:tag `%env.ACR_DOMAIN%/%env.PROJECT%:%env.DOCKER_TAG%;`

4.
- Name: `Helmfile Deploy`
- Type: `Command Line`
- Custom script: `cd ./helmfile/scripts && ./apply.sh`

## Terraform

[Terraform](https://www.terraform.io/intro/index.html 'Terraform intro') is an infrastructure as code (IaC) tool that allows you to build, change, and version infrastructure safely and efficiently.

OAS Unblock bot [Terraform is configured here](https://teamcity.dts-stn.com/buildConfiguration/OasUnlockBot_Terraform_TerraformOasUnblockBot?#all-projects 'Unblock Bot Terraform profile').

### Create Bot with Terraform

Follow the same steps to create a bot in Teamcity, with the following build step configuration:

- Runner type: `Command Line`
- Step name: `Terraform Init`
- Execute step: 
- Working directory: `%system.teamcity.build.checkoutDir%`
- Run: `Custom script`
- Custom script: `./terraform/azure/apply.sh`
- Stderr: `warning`
​- Run step with Docker: `zenika/terraform-azure-cli:release-6.1_terraform-1.0.6_azcli-2.28.1`
- Type: `Linux`
- Arguments: `--rm -e ARM_CLIENT_ID=%env.ARM_CLIENT_ID% -e ARM_CLIENT_SECRET=%env.ARM_CLIENT_SECRET% -e ARM_SUBSCRIPTION_ID=%env.ARM_SUBSCRIPTION_ID% -e ARM_TENANT_ID=%env.ARM_TENANT_ID%`

| Name | Value |
| --- | --- | 
| env.ARM_CLIENT_ID | %vault:dps-bdm-dev/teamcity-terraform-service-principal!/id% |
| env.ARM_CLIENT_SECRET |  %vault:dps-bdm-dev/teamcity-terraform-service-principal!/pass%  |
| env.ARM_SUBSCRIPTION_ID | %vault:dps-bdm-dev/azure!/dev-subscription-id% |
| env.ARM_TENANT_ID | %vault:dts-sre/azure!/tenant-id% |

The configurations are held in `/terraform/azure`.
