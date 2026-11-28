
#  RedLine

### Worker Broker for Node.js

A simple worker-based architecture for managing background tasks and asynchronous message processing.

## Documentation

Explore the complete installation guide, architecture, configuration, and implementation examples.

 **[Read the full RedLine documentation](https://redline-eta-six.vercel.app/)**

## Installation

```bash
npm install nahdi-redline
```

## Quick example

```js
import { Broker } from "nahdi-redline";

export const BrokersImage = new Broker({
  numberOfWorkers: 5,
  spawnWorkers: "workers",
  title: "worker"
});
```

---

Made with nahdi ❤️ for Node.js developers.
