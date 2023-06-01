# tickgpt

GPT-powered integration layer for TickTick automation workflows

## install

```
npm install tickgpt
```

## usage

```javascript
const TickGPT = require('tickgpt');

const client = new TickGPT({
  ticktickToken: process.env.TICKTICK_TOKEN,
  openaiKey: process.env.OPENAI_API_KEY
});

// Parse natural language into tasks
const tasks = await client.parse('Buy groceries tomorrow at 3pm and finish the report by Friday');

// Create tasks in TickTick
await client.createTasks(tasks);

// Smart task updates
await client.update('Move all marketing tasks to next week');

// Query and filter
const upcoming = await client.query('What do I have due this week?');
console.log(upcoming);
```

## license

MIT
