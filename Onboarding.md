# New Developer Onboarding

Welcome to [Project]! We're excited to have you and hope you'll find these resources helpful.

Onboarding resources:

| Section | Overview |
|--|--|
| [Tools](#tools) | Tools you will need to install on your machine |
| [Development Machine Setup](#development-machine-setup) | Development machine setup for this project |
| [Accounts](#accounts) | Accounts you will need access to |

## Tools

## Development Machine Setup

### Configuring an IDE

In this example, VSCode is used.  VSCode is strongly recommended, but any modern IDE will also work.

* Install VSCode from the following [page](https://code.visualstudio.com/) and follow the onscreen prompts
* Open VSCode, and install the following packages:
  * gotemplate-syntax
  * Prettier Code formatter


### Install npm

* In a new terminal, run the command `npm install -g ts-node`
*Once the installation is complete, you can now run `npm run start:dev` to launch the bot framework locally.

### Sync with Github

* To begin, ensure Git is installed on your machine.  See [here](https://github.com/git-guides/install-git) for an installation guide.
* Ensure your github account has access to the [repository](https://github.com/DTS-STN).  If you don't have access, reach out to your manager to have your access configured.
* Open a new terminal within VSCode, navigate to a folder you want the repo to be placed in (using cd / mkdir) and run the command `git clone https://github.com/DTS-STN/ei-callback-bot`

### Add the .env file into your repo

* The .env file contains ms azure keys required for setting up the chatbot
* The .env file will be provided to you separately by another dev, it is required to run the bot framework locally

## Accounts

| Section | Overview |
|--|--|
| Github | You should already have a Github account... otherwise, how are you reading this? :) |
| [Azure](https://portal.azure.com/ "Azure Portal") | Access to [Azure](https://portal.azure.com/ "Azure Portal") is provided by Microsoft SSO |
| [Resource group](#accounts) | Gain access to [virtual-assistant-dev](https://portal.azure.com/#@014gc.onmicrosoft.com/resource/subscriptions/19bddd49-8e73-4699-930d-74baa7e5751e/resourceGroups/virtual-assistant-dev/overview) group, ask any Admin. This contains all dev resources included LUIS and Azure Bot services. |

 


