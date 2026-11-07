# node-red-contrib-todoist-api

Node-RED nodes for the **Todoist API v1** – tasks, projects, sections, labels, comments and a generic query node for everything else.

Maintained fork of [`@foxleigh81/node-red-contrib-todoist-api`](https://github.com/foxleigh81/node-red-contrib-todoist-api) (no longer maintained). npm: [`@constablew/node-red-contrib-todoist-api`](https://www.npmjs.com/package/@constablew/node-red-contrib-todoist-api).

## Quick start

1. Install via *Menu → Manage palette → Install* (search `@constablew/node-red-contrib-todoist-api`) or:
   ```bash
   npm i --unsafe-perm @constablew/node-red-contrib-todoist-api
   ```
2. Drag a Todoist node into a flow, double-click it, click the pencil next to **Select Token** and paste your Todoist API token (Todoist → Settings → Integrations → Developer).
3. Send a message with the fields the node needs in `msg.payload`, e.g. for *Create a task*:
   ```json
   { "content": "Buy milk", "due_string": "tomorrow at 10:00" }
   ```
4. Read the result from `msg.payload.data` (HTTP status in `msg.payload.status`).

## Pages

- [[Node-Reference]] – every node with payload fields, examples and output
- [[Troubleshooting]] – common problems and how to debug them

## More

- Importable test flow with one inject per node and an automatic test: [`examples/todoist-test-flow.json`](https://github.com/ConstableW/node-red-contrib-todoist-api/blob/master/examples/todoist-test-flow.json)
- Report bugs or request features: [Issues](https://github.com/ConstableW/node-red-contrib-todoist-api/issues)
- The reference is also in the repository: [`docs/nodes.md`](https://github.com/ConstableW/node-red-contrib-todoist-api/blob/master/docs/nodes.md) (that file is the source, this wiki page is a copy)
