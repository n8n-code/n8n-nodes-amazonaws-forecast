# @n8n-dev/n8n-nodes-amazonaws-forecast

![amazonaws-forecast Banner](banner.svg)

[![npm version](https://img.shields.io/npm/v/@n8n-dev/n8n-nodes-amazonaws-forecast.svg)](https://www.npmjs.com/package/@n8n-dev/n8n-nodes-amazonaws-forecast)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

**Stop writing amazonaws-forecast API integrations by hand.**

Every time you connect n8n to amazonaws-forecast, you waste hours mapping endpoints, defining parameters, and debugging schemas. You copy-paste from docs, fix edge cases, and pray nothing breaks.

**What if connecting n8n to amazonaws-forecast took 5 minutes, not half a day?**

This node gives you **1+ resources** out of the box: **Default**: with full CRUD operations, typed parameters, and zero manual configuration.

---

## What You Get

- **Zero boilerplate**: Resources, operations, and fields are pre-configured and ready to use
- **Full CRUD**: Create, read, update, and delete support where the API allows it
- **Typed parameters**: No more guessing field types
- **Built-in auth**: API key authentication, ready to go
- **Declarative**: Native n8n performance, no custom execute() overhead

---

## Install

```bash
npm install @n8n-dev/n8n-nodes-amazonaws-forecast
```

**Or in n8n:**
1. **Settings → Community Nodes → Install**
2. Search: `@n8n-dev/n8n-nodes-amazonaws-forecast`
3. Click **Install**

---

## Quick Start

1. Install the node (above)
2. Add credentials: **amazonaws-forecast API** → paste your API key
3. Drag the **amazonaws-forecast** node into your workflow
4. Pick a resource → pick an operation → done.

That's it. No configuration files. No code. It just works.

---

## Resources

<details>
<summary><b>Default</b> (63 operations)</summary>

- Post Create Auto Predictor
- Post Create Dataset
- Post Create Dataset Group
- Post Create Dataset Import Job
- Post Create Explainability
- Post Create Explainability Export
- Post Create Forecast
- Post Create Forecast Export Job
- Post Create Monitor
- Post Create Predictor
- Post Create Predictor Backtest Export Job
- Post Create What If Analysis
- Post Create What If Forecast
- Post Create What If Forecast Export
- Post Delete Dataset
- Post Delete Dataset Group
- Post Delete Dataset Import Job
- Post Delete Explainability
- Post Delete Explainability Export
- Post Delete Forecast
- Post Delete Forecast Export Job
- Post Delete Monitor
- Post Delete Predictor
- Post Delete Predictor Backtest Export Job
- Post Delete Resource Tree
- Post Delete What If Analysis
- Post Delete What If Forecast
- Post Delete What If Forecast Export
- Post Describe Auto Predictor
- Post Describe Dataset
- Post Describe Dataset Group
- Post Describe Dataset Import Job
- Post Describe Explainability
- Post Describe Explainability Export
- Post Describe Forecast
- Post Describe Forecast Export Job
- Post Describe Monitor
- Post Describe Predictor
- Post Describe Predictor Backtest Export Job
- Post Describe What If Analysis
- Post Describe What If Forecast
- Post Describe What If Forecast Export
- Post Get Accuracy Metrics
- Post List Dataset Groups
- Post List Dataset Import Jobs
- Post List Datasets
- Post List Explainabilities
- Post List Explainability Exports
- Post List Forecast Export Jobs
- Post List Forecasts
- Post List Monitor Evaluations
- Post List Monitors
- Post List Predictor Backtest Export Jobs
- Post List Predictors
- Post List Tags For Resource
- Post List What If Analyses
- Post List What If Forecast Exports
- Post List What If Forecasts
- Post Resume Resource
- Post Stop Resource
- Post Tag Resource
- Post Untag Resource
- Post Update Dataset Group

</details>

---

## Why This Node?

**Without this node:**
- Hours of manual API integration
- Copy-pasting from amazonaws-forecast docs
- Debugging auth, pagination, error handling
- Maintaining your own client code

**With this node:**
- Install → configure → use. 5 minutes.
- Auto-generated from the official amazonaws-forecast OpenAPI spec
- Always up to date when the API changes
- Native n8n performance

---

## Auto-Generated
This node was auto-generated from the official **amazonaws-forecast** OpenAPI specification using
[@n8n-dev/n8n-openapi-node-ultimate](https://github.com/kelvinzer0/n8n-openapi-node-ultimate),
then validated against the live API so you get accurate types and real parameters, not guesswork.

When the amazonaws-forecast API updates, this node updates too.

---

## Support This Project

If this node saved you hours of work, consider supporting continued development, new APIs, better error handling, and faster updates.

[![Keep It Moving.](https://crypto-donate.insidexofficial.workers.dev/eyJ0aXRsZSI6IktlZXAgSXQgTW92aW5nIiwiZGVzYyI6Ik9uZSBkZXZlbG9wZXIgYnVpbHQgYSB0b29sIHRoYXQgYXV0by1nZW5lcmF0ZXNcbm44biBub2RlcyBmcm9tIGFueSBPcGVuQVBJIHNwZWMuXG5cbllvdXIgZG9uYXRpb24gZnVuZHMgbmV3IGZlYXR1cmVzLCBtb3JlIEFQSSBzdXBwb3J0LFxuYW5kIGJldHRlciB0b29saW5nIGZvciBldmVyeSBkZXZlbG9wZXIgYWZ0ZXIgeW91LiIsInRhcmdldCI6NTAwMCwiYWRkcmVzc2VzIjp7ImV0aGVyZXVtIjoiMHhmMDU1NWQ0MGRiRkI0ZTNCZjA3MDQ0MjgyQjc4RjJmRTFmNTFFZjcyIiwic29sYW5hIjoiNlpEVk5BYmpZZExEcXo4cGt3VUNHYllaNVV3QlFranB0QzU1Wk5vTFcybVUifSwiZGlzY29yZCI6Imh0dHBzOi8vZGlzY29yZC5nZy9wdERaOGU0aDkzIn0/badge)](https://n8n-code.github.io/membership/#/eyJ0aXRsZSI6IktlZXAgSXQgTW92aW5nIiwiZGVzYyI6Ik9uZSBkZXZlbG9wZXIgYnVpbHQgYSB0b29sIHRoYXQgYXV0by1nZW5lcmF0ZXNcbm44biBub2RlcyBmcm9tIGFueSBPcGVuQVBJIHNwZWMuXG5cbllvdXIgZG9uYXRpb24gZnVuZHMgbmV3IGZlYXR1cmVzLCBtb3JlIEFQSSBzdXBwb3J0LFxuYW5kIGJldHRlciB0b29saW5nIGZvciBldmVyeSBkZXZlbG9wZXIgYWZ0ZXIgeW91LiIsInRhcmdldCI6NTAwMCwiYWRkcmVzc2VzIjp7ImV0aGVyZXVtIjoiMHhmMDU1NWQ0MGRiRkI0ZTNCZjA3MDQ0MjgyQjc4RjJmRTFmNTFFZjcyIiwic29sYW5hIjoiNlpEVk5BYmpZZExEcXo4cGt3VUNHYllaNVV3QlFranB0QzU1Wk5vTFcybVUifSwiZGlzY29yZCI6Imh0dHBzOi8vZGlzY29yZC5nZy9wdERaOGU0aDkzIn0)

---

## License

MIT © [kelvinzer0](https://github.com/n8n-code)
