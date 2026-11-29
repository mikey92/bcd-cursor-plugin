# BCD for Cursor

BCD connects Cursor to computers you own. Install the BCD app on a Mac, Windows or Linux computer, sign in once, and Cursor's agent can work on that computer: read and edit files, run terminal commands, search folders, take screenshots and use a browser. It works on a computer other than the one Cursor runs on, for example a home Mac while you work on a laptop.

## What it adds

One remote MCP server, `bcd`, at `https://bcd.snack-wrap.com/mcp`. It uses OAuth: Cursor asks you to sign in to your BCD account the first time. Nothing runs locally from this plugin.

## Setup

1. Create a BCD account at https://bcd.snack-wrap.com and install BCD on each computer you want to use (the dashboard shows a one-line install command for macOS, Windows and Linux).
2. Install this plugin in Cursor.
3. When Cursor shows that BCD needs a sign-in (Settings › MCP), sign in with your BCD account and allow access.
4. Ask the agent to list your computers, then give it a task on one of them.

Each computer has its own permissions (read, write, run commands, screen and browser), set in the BCD dashboard. A computer only does what its permissions allow.

## Pricing

One computer is free. Plans with more computers are listed at https://bcd.snack-wrap.com/pricing.

## Support

https://bcd.snack-wrap.com/support

## License

MIT
