# Alfred Mail

> **An Alfred Automations Hub inbox where an agent drafts your replies and you hit send.**
>
> Mail on your own domain arrives through Cloudflare Email Routing. The agent reads each new message and drafts a reply; nothing goes out until you confirm.

Alfred Mail is a product of Alfred Automations Hub. Public contact: [alfredautomationhub.me@proton.me](mailto:alfredautomationhub.me@proton.me).

## Features

- Send and receive on your own domain: composer, threads, folders, search and attachments.
- An agent in the side panel that reads, searches, drafts and sends.
- Auto-drafts a reply to new mail; sending always needs your confirmation.
- A custom system prompt per mailbox, with chat history and every tool call shown.
- Each mailbox in its own Durable Object with SQLite; attachments in R2.
- MCP tools for your AI clients, acting on a mailbox by its address.

## Install on Every App

The gateway still installs this app under the id `openmail`. The name people see is Alfred Mail.

```bash
pnpm everyapp install https://github.com/every-app/open-mail
pnpm everyapp configure openmail
```

Needs a model key (OpenRouter first), a mail domain on Cloudflare with Email Sending, and R2 enabled. Details: [everyapp.com/docs/apps/openmail](https://everyapp.com/docs/apps/openmail)

Development: [docs/development.md](docs/development.md). Self-hosting: [docs/self-hosting.md](docs/self-hosting.md). Full runbook and every change from upstream: [docs/EVERY_APP.md](docs/EVERY_APP.md).

## License and modifications

Alfred Mail is a rebranded fork of [every-app/open-mail](https://github.com/every-app/open-mail), which forks Cloudflare's [agentic-inbox](https://github.com/cloudflare/agentic-inbox) (Apache-2.0; see the [blog post](https://blog.cloudflare.com/email-for-agents/)). Thanks to the Cloudflare team for building the original inbox. It is not an official Cloudflare product.

Files in this distribution were modified for the Alfred Mail rebrand (Apache License 2.0, section 4). The list of those files, and the retained upstream notices, are in [NOTICE](NOTICE). The license itself is unchanged: [LICENSE](LICENSE). These modifications are distributed under the same Apache-2.0 license. The name Alfred means Alfred Automations Hub.
