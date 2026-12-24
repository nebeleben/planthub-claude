# planthub-claude: PlantHub for Claude Code

Ask Claude about your plants. This plugin lets Claude find the [PlantHubs](https://planthubos.com)
on your network and read your plants' soil moisture, temperature, light, conductivity and battery,
now and over the last 30 days.

- **Read-only.** Nothing on a hub can be changed through it.
- **Local.** No cloud, no account, no telemetry.

Try: "how are my plants?", "which ones need water?", "when did I last water the basil?", or
`/planthub:plants` for a table of everything.

## Install

Node.js 22 or newer, PlantHubOS 1.1.0 or newer, and your computer on the same network as the hub.

```sh
claude plugin marketplace add nebeleben/planthub-claude
claude plugin install planthub@planthub
```

The first time, ask Claude to find your hub. It searches your network, shows what it found and
saves the hub when you agree. Or give it the hub's address (`planthub-xxxx.lan`, or its IP).

## Where it works

The plant tools come from a local server that this plugin starts on your computer with `node`. They
are available in Claude Code and Cowork when the session runs on your own computer. In Chat, and in
sessions that run in the cloud, only the skill and the command load: a cloud session cannot reach a
hub on your home network.

## What it talks to, and what it stores

Only your hubs, over plain HTTP on your local network, and only with `GET` requests. Searching for
hubs asks each address of your computer's own network (at most 254 per network, private networks only) whether
it is a PlantHub. The saved hubs are kept in `~/.plaiiin/planthub/hubs.json`, readable only by you;
there are no keys or passwords in it. What the tools report (names, readings) becomes part of your
conversation with Claude like any other tool result.

Details: [planthub-mcp](https://github.com/nebeleben/planthub-mcp#what-it-talks-to), the server
inside this plugin.

## What is in `plugin/dist/`

`plugin/dist/index.js` is the whole server in one file: [planthub-mcp](https://github.com/nebeleben/planthub-mcp)
and the open-source packages it uses (the MCP SDK, zod, ajv and others, listed with their licences
in `plugin/THIRD-PARTY-NOTICES.txt`). It is bundled so the plugin needs no `npm install`, and it is
not minified. To rebuild it yourself, from a checkout of planthub-mcp at the same version:
`npm ci && node bundle.mjs <folder>`, then compare `<folder>/dist/index.js` with this file.

## License

[Apache License 2.0](LICENSE).
