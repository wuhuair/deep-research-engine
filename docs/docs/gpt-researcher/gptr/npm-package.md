# npm package

The [deep-research-engine npm package](https://www.npmjs.com/package/deep-research-engine) is a WebSocket client for interacting with Deep Research Engine.

## Installation

```bash
npm install deep-research-engine
```

## Usage

```javascript
const GPTResearcher = require('deep-research-engine');

const researcher = new GPTResearcher({
  host: 'localhost:8000',
  logListener: (data) => console.log('logListener logging data: ',data)
});

researcher.sendMessage({
  query: 'Does providing better context reduce LLM hallucinations?',
  moreContext: 'Provide a detailed answer'
});
```
