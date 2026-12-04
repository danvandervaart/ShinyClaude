<p align="center">
  <img src="docs/ShinyClaude_Icon.png" width="96" alt="ShinyClaude icon">
</p>

# ShinyClaude: Claude Code inside Visual Studio

[![Visual Studio Marketplace](https://img.shields.io/badge/Visual%20Studio-Marketplace-5C2D91?logo=visualstudio)](https://marketplace.visualstudio.com/items?itemName=Keep-Flying.ShinyClaude)

A **feature-rich** Claude Code integration for Visual Studio. It isn't a thin chat box
bolted onto the IDE, and it's dressed head to toe in a loving **Firefly / Serenity** theme.

![The ShinyClaude chat window](docs/screenshots/overview.png)

This repository is the public home for ShinyClaude: the user guide, bug reports and
feature requests. The extension itself is installed from the
[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Keep-Flying.ShinyClaude).

## Features

- **Streaming chat, docked in VS.** Responses stream token by token. Ask, edit, run,
  and review changes without leaving the IDE.
- **Readable tool cards.** You see exactly what Claude runs, step by step.
- **Inline permission prompts.** You approve or deny each action before it happens.
- **The Engine Room.** One click drops you into a real Claude Code terminal (slash
  commands, the native TUI, everything) on the same conversation, then hands you back.
- **Multiple sessions in tabs.** Run several conversations or branches side by side.
- **Per-tab controls.** Set the model, reasoning effort and permission mode per session.
- **Screenshot paste.** Snip with Win+Shift+S and press Ctrl+V straight into the prompt.
- **Asides.** Ask a side question while Claude is mid-task without disturbing the thread.
- **Picks up where you left off.** Resumed and branched conversations render in full.

## Requirements

- Visual Studio 2022 **17.14 or later** (Community, Professional or Enterprise), x64.
- The **Claude Code CLI** installed and signed in. ShinyClaude drives the CLI you
  already use, so your account, models and settings carry over.
- .NET Framework 4.7.2 (ships with Visual Studio).

## Getting started

1. Install ShinyClaude from the
   [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Keep-Flying.ShinyClaude),
   or search for **ShinyClaude** in **Extensions ▸ Manage Extensions**.
2. Open **View ▸ Shiny Claude ▸ Launch** (or press **Ctrl+\\**, then **L**).
3. Start talking to Claude.

The full walkthrough is in the **[User Guide](docs/UserGuide.md)**.

## Reporting a problem

Open an [issue](../../issues/new/choose). The quickest route to a fix:

1. In the chat, click **⚙ ▸ About ▸ Mechanic's log ▸ Copy** soon after the problem.
2. Paste it into the bug report with what you did and what you expected.

The log has no message text, but it does contain folder paths, session ids and tab
settings, so **read it over before you post it**. Issues here are public.

## Privacy

ShinyClaude runs the Claude Code CLI on your machine. It sends nothing anywhere
itself: your conversations go to Anthropic through the CLI exactly as they would in a
terminal, under your own account and its settings. The **⚙ ▸ Privacy** page can switch
off the CLI's telemetry, error reporting and other non-essential traffic.

---

*Aim to misbehave, responsibly. Keep flyin'.*
