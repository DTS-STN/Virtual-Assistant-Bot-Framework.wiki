Language Understanding (LUIS)

## General concepts

Two key concepts in LUIS are utterances and intents.

- An utterance is a user's input via prompt or text.
- An intent represents a task or action the user wants to perform. It is a purpose or goal expressed in a user's utterance.

Define a set of intents that corresponds to actions users want to take in your application. 

For example, a travel app defines several intents:

| App intents | Example utterances |
| --- | --- |
| promptConfirmYes | "Yes" |
| | "Yes, thank you" |
| | "Yep" |
| promptConfirmNo | "No" |
| | "Nope" |
| | "false" |
| promptEmailConfirmNo | "That is not my email address" |
| | "Wrong email" |
| None | "Get me a cookie recipe" |
| | "Did the Raptors win?" |

All applications come with the predefined intent, "None", which is the fallback intent.

## Development

Each Bot uses the same Language Understanding resource which in Development, which is synced to [LUIS](https://www.luis.ai/applications "Go to LUIS.ai") using the EsDBDEDCSub Azure subscription. 

- Create options: `Authoring`
- Subscription: `EsDBDMDEDCSub`
- Resource Group: `virtual-assitant-dev`
- Name: `virtualassistantluisbdmdev-Authoring`
- Region: `West US`
- Authoring Tier: `Free`

### l118
 
English: [virtual-assistant-bot-en](https://www.luis.ai/applications/2c2e1d3a-bbc2-4e3a-bee8-8c9ad54ecaaa/versions/0.1/build/intents)
French: [virtual-assistant-bot-fr](https://www.luis.ai/applications/a0376c5c-6a0c-41ec-9b1a-6e79592fddf1/versions/0.1/build/intents)

### Naming conventions

| Intents | Used by |
| --- | --- |
| promptConfirmNo | All bots |
| promptConfirmYes | All bots |
| None | All bots |

### Keys

Keys are stored in the Azure key vault: [bot-secrets-ccfyp2](https://portal.azure.com/#@014gc.onmicrosoft.com/asset/Microsoft_Azure_KeyVault/KeyVault/subscriptions/19bddd49-8e73-4699-930d-74baa7e5751e/resourceGroups/virtual-assistant-dev/providers/Microsoft.KeyVault/vaults/bot-secrets-ccfyp2)

Update these keys in your `.env` file, and in .kt 

Find the keys under bot-secrets-ccfyp2 > Secrets:

- bdm-dev-virtual-assistant-luis-endpoint-access-key-1-en
- bdm-dev-virtual-assistant-luis-endpoint-access-key-1-fr
- bdm-dev-virtual-assistant-luis-endpoint-access-key-2-en
- bdm-dev-virtual-assistant-luis-endpoint-access-key-2-fr
- bdm-dev-virtual-assistant-luis-endpoint-app-id-en
- bdm-dev-virtual-assistant-luis-endpoint-app-id-fr
- bdm-dev-virtual-assistant-luis-endpoint-url-en
- bdm-dev-virtual-assistant-luis-endpoint-url-fr
- bdm-dev-virtual-assistant-luis-hostname-en
- bdm-dev-virtual-assistant-luis-hostname-fr


API and App ID keys are also found in the [LUIS resources](https://www.luis.ai/applications/2c2e1d3a-bbc2-4e3a-bee8-8c9ad54ecaaa/versions/0.1/manage/resources
) manager.

## Trouble-shooting

- Please **allow 30 minutes** for changes to bot settings to be reflected in all regions.
