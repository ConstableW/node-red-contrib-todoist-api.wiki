# Troubleshooting

## Where do I see what happened?

- Each node shows a status: green **Success** or red **API Error**.
- Wire a **debug** node to the output and set it to show the complete `msg.payload`. On success you get `status` and `data`; on an API error `msg.payload.response.status` and `msg.payload.response.data` contain the HTTP status and Todoist's error message.
- The repository contains an [importable test flow](https://github.com/ConstableW/node-red-contrib-todoist-api/blob/master/examples/todoist-test-flow.json) with one inject per node and a shared debug output. Its **Auto-Test** creates a throw-away project `ClaudeTest`, runs all nodes and deletes it again – a quick way to check that token and installation work.

## Common problems

| Symptom | Likely cause / fix |
| --- | --- |
| `No Todoist API token configured` | The node has no token config selected, or the config node has an empty token. Open the node → pencil next to *Select Token* → paste the token. |
| `msg.payload.id required` (or another field) | A required payload field is missing. See the [[Node-Reference]] for the fields of the node. |
| Status 401 / 403 | Token wrong, revoked or copied incompletely. Create a fresh token in Todoist (Settings → Integrations → Developer) and paste it again. |
| Status 400 | Todoist rejected the body: look at `msg.payload.response.data`. Typical: wrong value for a field, or two of `project_id` / `section_id` / `parent_id` in *Move a task* (exactly one is allowed). |
| Status 404 | The ID does not exist (any more) or belongs to another account. IDs are strings in API v1. |
| I get `{ results, next_cursor }` instead of an array | Only the *Custom query* node returns raw pages. All list nodes return the complete flat array in `msg.payload.data`. |
| Todoist nodes are missing in the palette | Restart Node-RED after installing. In a Home Assistant add-on the package must be listed in the add-on's Node-RED `package.json`. |
| Old flows with the previous package stop working | Remove `@foxleigh81/node-red-contrib-todoist-api` before installing this one; both register the same node types. Results of list nodes are now in `msg.payload.data` as before, but IDs and fields follow API v1. |

If it still does not work, open an [issue](https://github.com/ConstableW/node-red-contrib-todoist-api/issues) with the node, the payload (without secrets), the status and `msg.payload.response.data`. **Never post your API token.**
