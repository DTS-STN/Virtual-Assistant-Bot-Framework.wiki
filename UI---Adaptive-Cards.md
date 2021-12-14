## Notes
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

## In the Front-End

```vue
<!-- Attachments -->
      <div class="attachment" v-if="attachments">

        <!-- Display nodes of body object -->
        <div
          v-for="(attachment, index) in attachments[0].content.body"
          :key="index"
        >
          <span v-if="attachment.type === 'TextBlock'">
            {{ attachment.text }}
          </span>

          <img
            v-if="attachment.type === 'Image'"
            :src="icons[chequeIcon]"
            :alt="attachment.altText"
          />

          <span v-if="attachment.type === 'FactSet'">
            <ul class="factSet">
              <li v-for="(fact, index) in attachment.facts" :key="index">
                {{ fact.value }}
              </li>
            </ul>
          </span>
        </div>

        <!-- Display nodes of actions object -->
        <div
          v-for="(action, index) in attachments[0].content.actions"
          :key="index"
        >
          <a
            v-if="action.type === 'Action.OpenUrl'"
            :href="action.url"
            style="text-decoration: underline; color: blue"
          >
            {{ action.title }}
          </a>
        </div>

      </div>
```