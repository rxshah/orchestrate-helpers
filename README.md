# Orchestrate helpers

<img src="assets/icon.png" width="128">

Orchestrate helpers is the skill a Grok Bot loads when it owns a multi-part task whose pieces can run independently. It splits the work, runs short-lived background helpers in parallel, merges one result, and logs it to the coordinator.

## Install

### As a plugin

1. Install this plugin from the repo's marketplace listing. The add link goes here once Cursor lists it.

### By hand

1. Copy `skills/orchestrate-helpers` into the agent's skills folder.

## What it does

Prefer a script when the work is a set of API or public-URL lookups. Use helpers only for work a script cannot do, such as a browser site, judgment-heavy research, or separate long tasks.

Up to 3 read-only executor helpers need no extra approval. A new kind of browser helper, more than 3 helpers, or anything that touches money, orders, or sending needs the coordinator's OK first.

Helpers are not bots. They end when the subtask ends. Never create a new bot for a subtask.


## Contributing

Changes go through pull requests and are reviewed automatically before merge.
## License

MIT. See LICENSE.
