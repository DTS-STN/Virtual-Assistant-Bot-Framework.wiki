# New Developer Onboarding

Welcome to Virtual Assistant Bot Framework project! 
We're excited to have you and hope you'll find these resources helpful.

## On-boarding resources:

| Section | Overview |
|--|--|
| [Tools](#tools) | Tools you will need to install on your machine |
| [Development Machine Setup](#development-machine-setup) | Development machine setup for this project |
| [Accounts](#accounts) | Accounts you will need access to |

## Tools

- [restify](http://restify.com/) - Backend framework
- [TypeScript](https://www.typescriptlang.org/) - Backend programming language
- [Azure Cloud](https://www.azure.com) - Cloud provider
- [Data storage](TBD) - TBD

## Development Machine Setup

### Prerequisites

- [Node.js](https://nodejs.org) version 15.0 or higher

  ```bash
  # determine node version
  node --version
  ```

- [npm](https://www.npmjs.com/)
- [docker](https://docs.docker.com/get-docker/)
- [docker-compose](https://docs.docker.com/compose/install/)
- [bot-framework](https://dev.botframework.com/)

### Configuring an IDE

* Install VSCode from the following [page](https://code.visualstudio.com/) and follow the onscreen prompts
* Open VSCode, and install the following packages:
  * gotemplate-syntax
  * Prettier Code formatter

## Getting Started with Bot Building
### Clone the Bot repository

```bash
git clone https://github.com/DTS-STN/oas-unblock-bot
```

or

```back
git clone git@github.com:DTS-STN/oas-callback-bot.git
```

### Running the project with docker

1. Add a `.env` file to `root`

- `cp .config/.env.example ./.env`
- Update `.env` with variables provided by existing dev.

To run the server

```bash
make run-local-development
```

To tear down your environment:

```bash
make close-local
```

Workspaces:

- Server - `make local-server-workspace`

### .env setup
* The .env file contains ms azure keys required for setting up the chatbot
* The .env file will be provided to you separately by another dev, it is required to run the bot framework locally

- Add a `.env` file to the directory root
- `cp config/.env.example /.env`
- Update `/.env` with variables provided by existing dev.

### Running the project with npm

- Install modules

  ```bash
  npm install && npm install -g ts-node
  ```

- Start the bot

  ```bash
  npm run start:dev
  ```

### Sync with Github

* To begin, ensure Git is installed on your machine.  See [here](https://github.com/git-guides/install-git) for an installation guide.
* Ensure your github account has access to the [repository](https://github.com/DTS-STN).  If you don't have access, reach out to your manager to have your access configured.
* Open a new terminal within VSCode, navigate to a folder you want the repo to be placed in (using cd / mkdir) and run the command `git clone https://github.com/DTS-STN/ei-callback-bot`

### Deploy to Azure

For details on deploying to Azure resources, please see [Tooling > Dev environments](https://github.com/DTS-STN/Virtual-Assistant-Bot-Framework/wiki/Publishing "Wiki article")

## Accounts

| Section | Overview |
|--|--|
| Github | You should already have a Github account... otherwise, how are you reading this? :) |
| [Azure](https://portal.azure.com/ "Azure Portal") | Access to [Azure](https://portal.azure.com/ "Azure Portal") is provided by Microsoft SSO |
| [Resource group](#accounts) | Gain access to [virtual-assistant-dev](https://portal.azure.com/#@014gc.onmicrosoft.com/resource/subscriptions/19bddd49-8e73-4699-930d-74baa7e5751e/resourceGroups/virtual-assistant-dev/overview) group, ask any Admin. This contains all dev resources included LUIS and Azure Bot services. |

 


