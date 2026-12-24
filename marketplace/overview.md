# ShinyClaude — agent chat for Visual Studio

> ShinyClaude is an independent, unofficial extension. It isn't made by, endorsed by or affiliated with Anthropic, GitHub or Microsoft. Claude and Claude Code are trademarks of Anthropic; GitHub Copilot is a trademark of GitHub.
> Source of truth for docs, releases and issues:
> [github.com/danvandervaart/ShinyClaude](https://github.com/danvandervaart/ShinyClaude).

A **feature-rich** Visual Studio workspace for the Claude Code CLI — not a thin chat box
bolted onto the IDE — dressed head to toe in a loving **Firefly / Serenity** theme.
ShinyClaude is a full workspace for working with Claude Code: streaming conversation,
every tool call and permission in plain sight, a real interactive terminal when you
want it, and as many parallel sessions as you can juggle — all docked next to your
editor, all flying under the Serenity's colours.

## She's got personality

ShinyClaude wears its *Firefly* heart on its sleeve. Your chat **is** the ship —
Serenity herself — complete with a crew, bilingual English/Chinese signage straight
out of the 'verse, and themed touches in every corner. The interactive terminal is
**the Engine Room**; a quick side question is an **Aside**. It's a working tool that
happens to be a joy to fly. (And no, the theme never gets in the way of the work.)

## A deep integration, not a wrapper

- **Streaming chat, docked in VS** — responses stream token by token; ask, edit, run,
  and review changes without ever leaving the IDE.
- **Readable tool cards** — see exactly what Claude runs, step by step.
- **Inline permission prompts** — approve or deny each action before it happens.
- **The Engine Room** — one click drops you into a real Claude Code terminal (slash
  commands, the native TUI, everything) on the same conversation, then hands you back.
- **Multiple sessions in tabs** — run several conversations or branches side by side.
- **Per-tab controls** — set the model, reasoning effort, and permission mode per session.
- **Screenshot paste** — snip with Win+Shift+S and Ctrl+V straight into the prompt.
- **Asides** — fire a side question while Claude is mid-task, without disturbing the thread.
- **Picks up where you left off** — resumed and branched conversations render in full.
- **GitHub Copilot as a second engine** — switch any tab to GitHub Copilot (⋯ ▸ Change
  engines) and keep the same chat: streaming, tool cards, permission prompts, Hold, Fuel
  (premium requests), Old jobs, the Engine Room and the VS tools all work on Copilot tabs,
  with your Copilot plan's models in the model menu. Claude and Copilot tabs sit side by side.

## Review Claude's work like a captain

- **Change it before it lands** — open a proposed edit in Visual Studio's diff viewer,
  adjust it there, and Allow writes your version. Or keep and reject each change of an
  edit right on its permission card.
- **Comment on a plan, line by line** — your comments go back to Claude under the lines
  they're about. Open the plan in VS as Markdown.
- **Review all changes** — every file Claude changed, its diff one under the other, with
  Open in VS and Revert on each.
- **A true /btw** — Claude Code's own side question: it reads the conversation, answers
  without touching it, and remembers your earlier asides for follow-ups.
- **Diagrams and maths** — Mermaid diagrams and LaTeX formulas drawn right in the reply.
- **Copy, bookmark, quote** — copy a whole reply, bookmark the ones you'll want again,
  select text to quote it back or ask aside about it.
- **Fork, Try again, Send now** — try another approach in a new tab, resend a failed turn,
  or jump a queued message ahead.
- **Old jobs, sorted** — archive, auto-archive, groups and filters for past conversations.
- **Jobs under control** — stop one background job, or send a long command to the background.
- **MCP servers and plugins from settings** — add and remove MCP servers, install and
  switch Claude Code plugins, without the terminal.
- **Claude in Chrome** (optional) — let Claude test your web app in your own Chrome.
- **Carry on** — a tab that comes back after Visual Studio closed mid-turn picks up where it stopped.

## Requirements

- Visual Studio 2022 **17.14 or later** (Community, Professional, or Enterprise).
- The **Claude Code CLI** installed and signed in — ShinyClaude drives the CLI you
  already use, so your account, models, and settings carry over.
- .NET Framework 4.7.2 (ships with VS).
- **Optional, for GitHub Copilot tabs:** a GitHub Copilot plan, the **GitHub Copilot CLI**
  (`winget install GitHub.Copilot`, used to sign in and for the Engine Room), and the
  **.NET 10 runtime**. The first Copilot tab downloads the Copilot runtime once (about
  100 MB, from GitHub's releases).

## Getting started

Install, open the ShinyClaude pane, pick a working folder, and start talking to Claude.
The Engine Room — slash commands and the full TUI — is one click away. To use
GitHub Copilot instead, choose **Extensions ▸ Shiny Claude ▸ Set Up AI...**, sign in on
Copilot's card and click **Use GitHub Copilot**. To switch a single tab, pick ⋯ ▸ Change
engines.

## Support, docs and privacy

- **User guide:** [danvandervaart.github.io/ShinyClaude](https://danvandervaart.github.io/ShinyClaude/)
- **Bugs and feature requests:** [GitHub issues](https://github.com/danvandervaart/ShinyClaude/issues)
- **Release notes:** [CHANGELOG](https://github.com/danvandervaart/ShinyClaude/blob/main/CHANGELOG.md)
- **Privacy:** ShinyClaude sends nothing anywhere itself. Claude tabs talk to Anthropic through
  your own Claude Code CLI and account; GitHub Copilot tabs talk to GitHub through your own
  Copilot account. Claude in Chrome and bringing over claude.ai sessions are off until you use them.

*Aim to misbehave — responsibly. Keep flyin'.*
