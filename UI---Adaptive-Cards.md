# About Adaptive Cards

## Things to note
* You can’t host an image in the bot framework, it needs to be served through your theme
* The theme needs to have each card programmed to WCAG 2.1 AA specifications

## Schemas

Visit the [Schema Explorer](https://adaptivecards.io/explorer/) for full documentation of schemas

### Example: TextBlock with link

``` typescript
export const TextBlockWithLink = (text:string, link:string, linkText:string) => {
  return {
    '$schema': 'http://adaptivecards.io/schemas/adaptive-card.json',
    'type': 'AdaptiveCard',
    'version': '1.0',
    'body': [
      {
        'type': 'TextBlock',
        'text': `${text}`,
        'wrap': true
      }
    ],
    'actions': [
      {
        'type': 'Action.OpenUrl',
        'title': `${linkText}`,
        'url': `${link}`,
        'spacing' : 'medium',
        'style': 'positive',
        'wrap': true
      }
    ]
  }
};
```

## How we use them

There is an integration utility in [/src/cards/index.ts](https://github.com/DTS-STN/oas-unblock-bot/blob/main/src/cards/index.ts "Visit the repo"):

```typescript

import { MessageFactory, CardFactory } from 'botbuilder';

export * from './uiSchemaDirectDeposit'
export * from './uiSchemaLookup'
export * from './uiSchemaUtil'

// Helper function to attach adaptive card.
export function addACard(schema:any): any {
	let card:any;
	let message:any;

	card = CardFactory.adaptiveCard(schema);
	return message = MessageFactory.attachment(card);
}

// Helper function to return an adaptive card.
export function adaptiveCard(stepContext:any, card:any): any {
	return stepContext.context.sendActivity(addACard(card));
}
```

It is used in the following way:

```typescript
import {adaptiveCard, TextBlock, TextBlockWithLink} from '../../cards';

...

await adaptiveCard(stepContext, TextBlock(dialogMsg));
```