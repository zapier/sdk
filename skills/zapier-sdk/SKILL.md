---
name: zapier-sdk
description: |
  Zapier SDK for TypeScript and its CLI. Programmatic access to 9,000+ apps on a user's behalf via
  Zapier's connections. Use when writing code or shell commands that run actions in third-party apps
  (send an email, upsert a CRM record, look up a spreadsheet row, post to a chat) without managing
  per-app OAuth or vendor SDKs. For anything that runs on a trigger or a schedule, use
  workflows-create, or workflows-modify, workflows-list and workflows-history for an existing
  one. Triggers: "zapier sdk", "zapier-sdk", "@zapier/zapier-sdk", "runAction",
  "run zapier action", "connect to app via zapier", "zapier connection", "zapier tables",
  "list actions for zapier app", "getActionInputFieldsSchema", "createZapierSdk".
metadata:
  author: zapier
---

# Zapier SDK

`@zapier/zapier-sdk` is a TypeScript library and `@zapier/zapier-sdk-cli` is its CLI (`npx zapier-sdk ...`). Both run actions in 9,000+ apps through the user's Zapier connections. Use them when the deliverable is code or a shell command. For work that Zapier runs on a trigger or a schedule, use the workflow skills: `workflows-create` to build one, and `workflows-modify`, `workflows-list` or `workflows-history` for an existing one.

## Install and log in

```bash
npm install @zapier/zapier-sdk
npm install -D @zapier/zapier-sdk-cli
npx zapier-sdk get-profile   # prints the account; fails when not logged in
npx zapier-sdk login         # opens a browser; ask the user first
```

## Discover, do not guess

The CLI and the installed package describe the installed version. When they disagree with this skill or with what you remember, trust them.

- `npx zapier-sdk --help` lists the commands, and `npx zapier-sdk <command> --help` lists a command's arguments and flags. Pass `--json` to a command whose output you parse.
- `node_modules/@zapier/zapier-sdk/AGENTS.md` and `README.md` document every SDK method and its parameters.
- Look up keys before using them: `list-apps --search <term>`, `list-actions <app>`, `list-action-input-fields <app> <action-type> <action>`, and `get-action-input-fields-schema` for the full input schema. Fields often depend on the connection, so pass `--connection`. Skip actions with `is_hidden: true`; they are not on the stable surface and may stop working.

## Connections

Every action runs through a connection. Get one with `find-first-connection <app> --owner me --json`, or `zapier.findFirstConnection({ app, owner: "me" })`. Users often have several connections for one app; take the first unless the user names one. Only the user can create a connection, in a browser: show them the URL from `get-connection-start-url <app>`, then run `wait-for-new-connection`.

## Run an action

```typescript
import { createZapierSdk } from "@zapier/zapier-sdk";

const zapier = createZapierSdk(); // uses the CLI login
const { data: connection } = await zapier.findFirstConnection({ app: "github", owner: "me" });
const { data, nextCursor } = await zapier.runAction({
  app: "github",
  actionType: "read",
  action: "repo",
  connection: connection.id,
  inputs: {},
});
```

- The short slug (`github`) works as the app key, and so does the implementation name (`GitHubCLIAPI`).
- `runAction` and every list method return one page: `{ data: T[], nextCursor }`. `data` is always an array, also for a search or write that returns one item.
- To read every page, iterate `.pages()` or `.items()` on the call, and cap the total with `maxItems`. CLI list commands take `--max-items`, `--page-size` and `--cursor`.
- For servers and CI, authenticate with client credentials instead of the CLI login: `createZapierSdk({ credentials: { type: "client_credentials", clientId, clientSecret } })`.

## Call a vendor API directly

When no action covers a call, `zapier.fetch(url, { connection, method })` sends it with the connection's credentials and returns a `Response`. From the shell, use `npx zapier-sdk curl <url> --connection <id> -i`. Paginate the vendor's API by its own rules, for example by following its `Link` header.

## Vendor rate limits

A vendor's 429 reaches your code. `run-action` fails with `ZAPIER_ACTION_ERROR`, and the message ends with `..., N)`, where `N` is the Retry-After in seconds. Wait `N` seconds, then retry, and throttle bursts. Do not rely on `--max-network-retries` for these.
