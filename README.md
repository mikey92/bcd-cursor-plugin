# BCD for Cursor — Remote PC, Mac, Desktop & Terminal MCP

[![Website](https://img.shields.io/badge/Website-usebcd.com-2563eb?style=flat-square)](https://usebcd.com)
[![Add to Cursor](https://img.shields.io/badge/Cursor-1--Click_Install_MCP-000000?style=flat-square)](https://cursor.com/install-mcp?name=BCD&config=eyJ1cmwiOiJodHRwczovL2JjZC5zbmFjay13cmFwLmNvbS9tY3AifQ%3D%3D)

[BCD](https://usebcd.com) connects Cursor's agent to **other computers you own** — a home Mac mini, an office [Windows 10/11 PC](https://usebcd.com/windows), or a Linux workstation — without opening inbound ports, configuring SSH keys, or keeping ngrok tunnels alive. Read and edit local files with 1-click Undo, run bash/zsh or PowerShell commands, inspect [Excel](https://usebcd.com/apps/excel), [Word](https://usebcd.com/apps/word), and [PDF](https://usebcd.com/apps/pdf) files, run [Xcode iOS builds](https://usebcd.com/ios), and automate your logged-in browser.

## What it adds

One OAuth 2.1 Remote MCP server (`bcd`) at `https://bcd.snack-wrap.com/mcp`. Cursor prompts you to sign in to your BCD account on first connection — no static API tokens in dotfiles and nothing running locally inside this plugin.

## Setup

1. Create a free BCD account at [usebcd.com](https://usebcd.com) and run the one-line installer on each Mac, Windows PC, or Linux machine you want to control.
2. Click [**Add to Cursor**](https://cursor.com/install-mcp?name=BCD&config=eyJ1cmwiOiJodHRwczovL2JjZC5zbmFjay13cmFwLmNvbS9tY3AifQ%3D%3D) or install this plugin in Cursor (guide: [usebcd.com/help/connect-coding-apps](https://usebcd.com/help/connect-coding-apps)).
3. Complete the one-time OAuth 2.1 sign-in in Cursor (`Settings › MCP`) and approve access (including optional `bcd:read` Read-only scope).
4. Ask Cursor's agent to call `list_devices`, then run tasks across any of your paired computers.

Every computer starts **read-only** inside folders you choose; write, terminal, UI, and clipboard permissions are controlled per computer on your BCD dashboard ([Security & Ed25519 Verification](https://usebcd.com/security)).

## Comparisons, Pricing & Support

- **Comparisons:** [BCD vs Desktop Commander](https://usebcd.com/compare/desktop-commander) · [BCD vs Local MCP over ngrok](https://usebcd.com/compare/local-mcp-ngrok) · [BCD vs Shellway](https://usebcd.com/compare/shellway)
- **Pricing:** 1 computer is free indefinitely (7,500 tool calls/month; 14-day Personal trial for up to 3 computers). Unlimited tool-call plans start at $3.99/month: [usebcd.com/pricing](https://usebcd.com/pricing)
- **CLI Helper & Full Tool Reference:** [github.com/mikey92/bcd-mcp](https://github.com/mikey92/bcd-mcp) · [usebcd.com/llms-full.txt](https://usebcd.com/llms-full.txt)
- **Support & Privacy:** [usebcd.com/support](https://usebcd.com/support) · [usebcd.com/privacy](https://usebcd.com/privacy)

## License

MIT (`LICENSE`).
