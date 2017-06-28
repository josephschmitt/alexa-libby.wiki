Libby is a [NodeJS](https://nodejs.org) function written to be deployed as an [Amazon Lambda](https://aws.amazon.com/lambda/) function in response to events from the [Alexa Skills Kit](https://alexa.design) SDK.

## Source Files

The project source files are contained in the [`src/`](../blob/master/src) directory. All source files are written in ES6/ES2017, and compiled down to code that can run on the version of NodeJS on Lambda using [Babel](https://babeljs.io).

### API

### Handlers

### Responses

## Models

The [`models/`](../blob/master/models) contains files used to generate the Interaction Models the ASK uses to interpret what you've asked Alexa to do. The primary way this works is through the use of sample utterances, which are phrases you provide to Alexa that shows how you should parse what the user is asking for.

Alexa works best by giving it as many different phrases and wordings as possible. Since it can get wholly unmanageable to hand-write a bunch of variations of the same phrases, we instead use the [alexa-utterances](https://www.npmjs.com/package/alexa-utterances) project to take a model template and use it to generate a huge list of sample utterances. The template model used to generate each slot can be found in [`models/schemas/`](../blob/master/models/schemas). Contributions to these models is highly encouraged, as the more variation we have the more accurate Alexa will be.

## Unit Tests