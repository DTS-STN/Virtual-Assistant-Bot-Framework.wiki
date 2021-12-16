Language Understanding (LUIS)

## How to use

### Development

Each Bot uses the same Language Understanding resource which in Development, which is synced to [LUIS](https://www.luis.ai/applications "Go to LUIS.ai") using the EsDBDEDCSub Azure subscription. 

- Create options: `Authoring`
- Subscription: `EsDBDMDEDCSub`
- Resource Group: `virtual-assitant-dev`
- Name: `DEDC-bot-framework-prototypes`
- Region: `West US`
- Authoring Tier: `Free`

#### Localisation:
 
English: [virtual-assistant-bot-en](https://www.luis.ai/applications/2c2e1d3a-bbc2-4e3a-bee8-8c9ad54ecaaa/versions/0.1/build/intents)
French: [virtual-assistant-bot-fr](https://www.luis.ai/applications/a0376c5c-6a0c-41ec-9b1a-6e79592fddf1/versions/0.1/build/intents)

#### Naming conventions


## Credentials

API and App ID keys are found in the [LUIS resources](https://www.luis.ai/applications/2c2e1d3a-bbc2-4e3a-bee8-8c9ad54ecaaa/versions/0.1/manage/resources
) manager.

They are also found in our Azure key vault:
[bdmDevDPSKeyVault](https://portal.azure.com/#@014gc.onmicrosoft.com/resource/subscriptions/19bddd49-8e73-4699-930d-74baa7e5751e/resourceGroups/ESdCDPSBDMDepot/providers/Microsoft.KeyVault/vaults/bdmDevDPSKeyVault/overview)

Find the keys under bdmDevDPSKeyVault - Secrets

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

## Trouble-shooting

- Please **allow 30 minutes** for changes to bot settings to be reflected in all regions.
