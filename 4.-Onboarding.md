# Technology Stack

- [restify](http://restify.com/) - Backend framework
- [TypeScript](https://www.typescriptlang.org/) - Backend programming language
- [Azure Cloud](https://www.azure.com) - Cloud provider
- [Data storage](TBD) - TBD

## Prerequisites

- [Node.js](https://nodejs.org) version 15.0 or higher

  ```bash
  # determine node version
  node --version
  ```

- [npm](https://www.npmjs.com/)
- [bot-framework](https://dev.botframework.com/)
- [bot-framework-emulator](https://github.com/Microsoft/BotFramework-Emulator/releases)
- [docker](https://docs.docker.com/get-docker/)
- [docker-compose](https://docs.docker.com/compose/install/)
- [Git](https://github.com/git-guides/install-git) 
- [VSCode](https://code.visualstudio.com/)
  - Install the following packages:
    - gotemplate-syntax
    - Prettier Code formatter

## Local development

### Clone an existing Virtual Assistant Bot

```bash
git clone https://github.com/DTS-STN/oas-unblock-bot
```

or

```bash
git clone git@github.com:DTS-STN/oas-callback-bot.git
```

### Run the project

1. Add a `.env` file to `root`

- `cp .config/.env.example ./.env`
- Update root `.env` with variables provided by existing dev or found in Azure app settings.

#### Docker

##### Start

To run the server

```bash
make run-local-development
```

##### Stop

To tear down your environment:

```bash
make close-local
```

##### Workspaces

```bash
make local-server-workspace`
```

#### NPM

##### Install packages

```bash
npm install && npm install -g ts-node
```

##### Start development server

```bash
npm run start:dev
```

##### Bot Framework Emulator

[Bot Framework Emulator](https://github.com/microsoft/botframework-emulator) is a desktop application that allows bot developers to test and debug their bots on localhost or running remotely through a tunnel.

Install the [latest Bot Framework Emulator](https://github.com/Microsoft/BotFramework-Emulator/releases)

1. Launch Bot Framework Emulator
2. File -> Open Bot
3. Enter a Bot URL of `http://localhost:3978/api/messages`
4. Enter a Dev Bot URL `https://dts-oas-unblock-bot-dev.bdm-dev.dts-stn.com/api/messages`. If you are using docker container or connect to dev env from your local laptop, please download ngrok and config as below, otherwise skip this step.
5. Enter MicrosoftAppId and MicrosoftAppPassword from your .env file

## Development Concepts

You should be familiar with [how bots work](https://docs.microsoft.com/en-us/azure/bot-service/bot-builder-basics?view=azure-bot-service-4.0) (including [what a turn is](https://docs.microsoft.com/en-us/azure/bot-service/bot-builder-basics?view=azure-bot-service-4.0#defining-a-turn)) and [managing state](https://docs.microsoft.com/en-us/azure/bot-service/bot-builder-concept-state?view=azure-bot-service-4.0).

| Term | Description |
| -- | -- |
| [Attachment](https://docs.microsoft.com/en-us/azure/bot-service/bot-builder-howto-add-media-attachments?view=azure-bot-service-4.0&tabs=javascript) | Method for attaching complex content schemas and adaptive cards. |
| [Adaptive Cards]() | Adaptive Cards are platform-agnostic snippets of UI, authored in JSON, that apps and services can openly exchange. When delivered to a specific app, the JSON is transformed into native UI that with helps design and integration of light-weight UI in the Bot framework. |
| [Dialog](https://docs.microsoft.com/en-us/azure/bot-service/bot-builder-concept-waterfall-dialogs?view=azure-bot-service-4.0) | Dialogs are a central concept in the SDK, providing ways to manage a long-running conversation with the user. A dialog performs a task that can represent part of or a complete conversational thread. It can span just one turn or many, and can span a short or long period of time.|
| [LUIS]() | Language Understanding (LUIS) is a cloud-based conversational AI service that applies custom machine-learning intelligence to a user's conversational, natural language text to predict overall meaning, and pull out relevant, detailed information. |
| [Prompts](https://docs.microsoft.com/en-us/azure/bot-service/bot-builder-concept-waterfall-dialogs?view=azure-bot-service-4.0#prompts) | Prompts, within the dialogs library, provide an easy way to ask the user for information and evaluate their response. For example for a number prompt, you specify the question or information you are asking for, and the prompt automatically checks to see if it received a valid number response. If it did, the conversation can continue; if it didn't, it will re-prompt the user for a valid answer. Behind the scenes, prompts are a two-step dialog. First, the prompt asks for input; second, it returns the valid value, or starts from the top with a reprompt. |
| [Waterfall](https://docs.microsoft.com/en-us/azure/bot-service/bot-builder-concept-waterfall-dialogs?view=azure-bot-service-4.0) | A waterfall dialog is a specific implementation of a dialog that is commonly used to collect information from the user or guide the user through a series of tasks. Each step of the conversation is implemented as an asynchronous function that takes a waterfall step context (step) parameter. At each step, the bot prompts the user for input (or can begin a child dialog, but that it is often a prompt), waits for a response, and then passes the result to the next step. The result of the first function is passed as an argument into the next function, and so on. |

## Testing

### Unit-tests

Unit tests are described using Mocha and Chai.

`npm run tests`

### Integration Tests

No integration tests at this time.

### Pipeline tests

When deployed, the tests performed in `npm run tests` are triggered by Git pull requests as part of the Azure deployment pipeline.

## Deploy to Azure

For details on deploying to Azure resources, please see [Tooling > Dev environments](https://github.com/DTS-STN/Virtual-Assistant-Bot-Framework/wiki/Publishing "Wiki article")

