<p align="center">
  <img src="docs/social-preview.png" alt="ShinyClaude: Claude Code inside Visual Studio" width="820">
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/danvandervaart/ShinyClaude?label=download&color=c98c3c"></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=Keep-Flying.ShinyClaudeVS"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Visual%20Studio-Marketplace-5C2D91?logo=visualstudio"></a>
  <img alt="Visual Studio 2022 17.14+" src="https://img.shields.io/badge/Visual%20Studio-2022%2017.14%2B-68217A">
  <img alt="Free" src="https://img.shields.io/badge/price-free-2ea44f">
  <a href="https://danvandervaart.github.io/ShinyClaude/"><img alt="User Guide" src="https://img.shields.io/badge/docs-User%20Guide-c98c3c"></a>
</p>

<p align="center">
  <a href="../../releases/latest/download/ShinyClaude.vsix"><b>Download the VSIX</b></a> ·
  <a href="https://marketplace.visualstudio.com/items?itemName=Keep-Flying.ShinyClaudeVS"><b>Marketplace</b></a> ·
  <a href="https://danvandervaart.github.io/ShinyClaude/"><b>User Guide</b></a> ·
  <a href="../../issues/new?template=bug_report.yml"><b>Report a bug</b></a> ·
  <a href="../../issues/new?template=feature_request.yml"><b>Request a feature</b></a>
</p>

# ShinyClaude

**Claude Code, docked inside Visual Studio.** It's a full workspace rather than a thin
chat box bolted onto the IDE. You get streaming conversation, every tool call and
permission in plain sight, a real interactive terminal when you want one, and as many
parallel sessions as you can juggle. It's all dressed head to toe in a loving
**Firefly / Serenity** theme.

ShinyClaude drives the Claude Code CLI you already use, so your account, models,
settings, `CLAUDE.md` files and MCP servers all carry over. Any tab
can run on **GitHub Copilot** instead, with the same chat. See the [Changelog](CHANGELOG.md).

> This repository is ShinyClaude's public home: downloads, the user guide, release
> notes, bug reports and feature requests. **[Download the latest VSIX](../../releases/latest/download/ShinyClaude.vsix)**,
> or install it from the
> [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Keep-Flying.ShinyClaudeVS).

## Contents

- [Features](#features)
- [A look around](#a-look-around)
- [Requirements](#requirements)
- [Install and first run](#install-and-first-run)
- [Documentation](#documentation)
- [FAQ](#faq)
- [Getting help](#getting-help)
- [Privacy](#privacy)
- [Changelog](CHANGELOG.md)

## Features

| | |
|---|---|
| **Streaming chat, docked in VS** | Responses stream token by token. Ask, edit, run and review changes without leaving the IDE. |
| **Readable tool cards** | Every Read, Grep, Edit and command Claude runs is shown step by step, folded into tidy rows. |
| **Inline permission prompts** | Approve or deny each action before it happens, see the diff in Visual Studio's compare window, or tell Claude what to do instead. |
| **Permission modes per tab** | From *By the book* (asks every time) and *Mal's plan* (read-only) to *Autopilot* and *Off the grid*. |
| **The Engine Room** | One click drops you into a real Claude Code terminal (slash commands, the native TUI, everything) on the same conversation, then hands you back. |
| **Multiple sessions in tabs** | Run several conversations or branches side by side. Pick up any past conversation from *Old jobs*. |
| **Per-tab model and effort** | Set the model, reasoning effort and permission mode for each session, even mid-conversation. |
| **Visual Studio aware** | Send files, selections and failed builds to Claude, `@`-mention files, drop files on the chat, and click a file name in a reply to open it at that line. |
| **Undo with confidence** | The Ship's log lists every file Claude changed with a Revert button, and *Come about* rewinds code to an earlier turn. |
| **Agents and workflows in view** | The duty roster shows Claude's task list, and helper agents report in as a convoy you can follow. |
| **Plan usage at a glance** | *Hold* shows how full the conversation is and *Fuel* shows your plan's limits. |
| **GitHub Copilot as a second engine** | Switch any tab to GitHub Copilot (⋯ ▸ Change engines) and keep the same chat: tool cards, permission prompts, Hold, Fuel (premium requests), Old jobs, the Engine Room and the VS tools. Your Copilot plan's models fill the model menu. |
| **Set Up AI, in one place** | Claude and GitHub Copilot side by side: who is signed in, on which plan, and which one new tabs open on. The first line of **Extensions ▸ Shiny Claude** shows whether the AI is on. |
| **Tell your tabs apart** | Each tab has its own colour, and the message box shows the colour, name and engine of the tab you're typing to. Too many tabs to fit? The strip becomes one dropdown. |
| **Change it before it lands** | Edit a proposed change in Visual Studio's diff viewer and Allow writes your version, or keep and reject each change of an edit right on the prompt. Comment on a plan line by line. Review every changed file in one card. |
| **Rich replies** | Mermaid diagrams and LaTeX maths drawn in the reply. Copy a whole reply, bookmark the ones you need again, select text to quote it or ask about it. |
| **Fork, Try again, Send now** | Try another approach in a new tab, resend a failed turn, or jump a waiting message ahead. Tabs that come back after VS closed mid-turn carry on. |
| **Screenshot paste** | Snip with Win+Shift+S and press Ctrl+V straight into the prompt. |
| **Asides (a true /btw)** | Ask a side question while Claude is mid-task without disturbing the thread: Claude Code's own /btw, which remembers your earlier asides for follow-ups. |
| **Old jobs, sorted** | Search, rename, archive (also by itself after quiet days), group and delete past conversations, or bring one over from claude.ai. |
| **Jobs, MCP servers and plugins** | Stop one background job or send a long command to the background. Add and remove MCP servers and install Claude Code plugins from settings. |
| **Claude in Chrome** | Optional: let Claude test your web app in your own Chrome, with Anthropic's extension. |
| **Themes** | Browncoat, Alliance and Classic, or blend in with Visual Studio's own light or dark theme. |
| **Privacy controls** | Switch off the CLI's telemetry, error reporting and non-essential traffic from one page. |

## A look around

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/permission.png" alt="A permission prompt"><br><sub><b>Claude asks before running a command.</b> Approve, deny, or say why not.</sub></td>
    <td width="50%"><img src="docs/screenshots/tabs.png" alt="Tabs"><br><sub><b>Each tab is its own conversation.</b> The second one is waiting for an answer.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/shipslog.png" alt="Ship's log"><br><sub><b>Ship's log.</b> Every file Claude changed, each with a Revert button.</sub></td>
    <td><img src="docs/screenshots/jobs.png" alt="Workflow agents"><br><sub><b>Working the problem.</b> A workflow's agents, phase by phase.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/usage.png" alt="Fuel"><br><sub><b>Fuel.</b> Your account and the plan's limits.</sub></td>
    <td><img src="docs/screenshots/vstheme-light.png" alt="Light theme"><br><sub><b>Blend in.</b> Follow Visual Studio's own theme.</sub></td>
  </tr>
</table>

More pictures of every part of the chat are in the [User Guide](https://danvandervaart.github.io/ShinyClaude/).

## Requirements

- **Visual Studio 2022 17.14 or later**: Community, Professional or Enterprise, x64.
- **Claude Code CLI**, installed and signed in with a Claude subscription (Pro, Max,
  Team or Enterprise) or an Anthropic Console account. If you're not signed in yet,
  ShinyClaude walks you through it.
- **Microsoft Edge WebView2 Runtime**, which is already on current Windows 10 and 11.
- .NET Framework 4.7.2, which ships with Visual Studio.
- **Optional, for GitHub Copilot tabs:** a GitHub Copilot plan (Free, Pro, Pro+, Business
  or Enterprise), the **GitHub Copilot CLI** to sign in (`winget install GitHub.Copilot`),
  and the **.NET 10 runtime**. The first Copilot tab downloads the Copilot runtime from
  GitHub once (about 100 MB).

## Install and first run

1. Install ShinyClaude in one of two ways, then restart Visual Studio:
   - **Download** [`ShinyClaude.vsix`](../../releases/latest/download/ShinyClaude.vsix) from the
     [latest release](../../releases/latest). Close Visual Studio, double-click the file and
     click **Install**.
   - **Marketplace:** search for **ShinyClaude** in **Extensions ▸ Manage Extensions**, or use the
     [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Keep-Flying.ShinyClaudeVS)
     page. Visual Studio keeps it updated for you.
2. Open a solution, then **Extensions ▸ Shiny Claude ▸ Launch**, or press **Ctrl+\\** then **L**.
3. If Claude Code isn't signed in on this computer, **Set up AI** opens over the chat. Choose
   your account type on Claude's card and click **Sign in**.
4. Type what you want and press **Enter**. Claude works in the open solution's folder.
5. *(Optional)* To use GitHub Copilot: choose **Extensions ▸ Shiny Claude ▸ Set Up AI...**,
   sign in on Copilot's card and click **Use GitHub Copilot**. To switch a single tab, pick
   **⋯ ▸ Change engines** in it.

## Documentation

| Read it | Covers |
|---|---|
| **[User Guide (web)](https://danvandervaart.github.io/ShinyClaude/)** | The whole guide on one page with every picture. Good for reading or sharing. |
| **[User Guide (Markdown)](docs/UserGuide.md)** | The same guide, readable right here on GitHub. |
| [Getting started](docs/UserGuide.md#getting-started) · [A quick tour](docs/UserGuide.md#a-quick-tour) | Opening the chat, signing in, and finding your way around. |
| [Chatting with Claude](docs/UserGuide.md#chatting-with-claude) · [Telling Claude which files to look at](docs/UserGuide.md#telling-claude-which-files-to-look-at) | Sending messages, pictures, files and selections. |
| [Visual Studio's editor and builds](docs/UserGuide.md#visual-studios-editor-and-builds) | Unsaved files, failed builds and editor settings. |
| [Model, effort and permissions](docs/UserGuide.md#model-effort-and-permissions) · [Slash commands](docs/UserGuide.md#slash-commands) | Controlling how Claude works. |
| [Checking and undoing Claude's changes](docs/UserGuide.md#checking-and-undoing-claudes-changes) | The Ship's log, Revert, and rewinding code to a turn. |
| [Tabs and conversations](docs/UserGuide.md#tabs-and-conversations) · [The terminal](docs/UserGuide.md#the-terminal-engine-room) | Working in parallel and dropping to the native CLI. |
| [GitHub Copilot tabs](docs/UserGuide.md#github-copilot-tabs) | Running a tab on GitHub Copilot: what you need, what works, what's different. |
| [Settings](docs/UserGuide.md#settings) · [Keyboard shortcuts](docs/UserGuide.md#keyboard-shortcuts) | Themes, privacy, MCP servers, folders and every shortcut. |
| [When something goes wrong](docs/UserGuide.md#when-something-goes-wrong) | What each warning means and what to do about it. |
| [Changelog](CHANGELOG.md) | What's new in each release. |
| [`releases/ShinyClaude.vsix`](releases/ShinyClaude.vsix) | The newest build, 1.0.47. |
| [Third-party notices](THIRD-PARTY-NOTICES.md) | Open-source components bundled in the extension. |

## FAQ

**Do I need an API key?**
No. Sign in with a Claude subscription (Pro, Max, Team or Enterprise) or an Anthropic
Console account, the same way the Claude Code CLI does.

**Does it replace the Claude Code CLI?**
No, it drives it. ShinyClaude runs the CLI you have installed, so anything you've set
up for Claude Code (settings, `CLAUDE.md`, MCP servers, slash commands) works here too.
The Engine Room opens the CLI's own terminal UI on the same conversation.

**Can I use GitHub Copilot instead of Claude?**
Yes, per tab. **⋯ ▸ Change engines** switches a tab to GitHub Copilot, and Claude and
Copilot tabs can run side by side. You need a Copilot plan, the GitHub Copilot CLI to sign
in, and the .NET 10 runtime. Copilot tabs use your Copilot plan's models and premium
requests. See [GitHub Copilot tabs](docs/UserGuide.md#github-copilot-tabs).

**Can Claude change my code without asking?**
Only if you let it. The default permission mode, *By the book*, asks before every
change or command. You choose the mode per tab, and *Off the grid* turns the chip blue
so you don't forget it's on.

**Can I undo what Claude did?**
Yes. The Ship's log lists every file Claude changed with a Revert button, and
*Come about* rewinds the code to an earlier turn. See
[Checking and undoing Claude's changes](docs/UserGuide.md#checking-and-undoing-claudes-changes).

**Is the Firefly theme going to get in my way?**
No. The labels are themed but every control says what it does, and you can switch to
the *Classic* theme or follow Visual Studio's own light or dark theme.

**The chat is frozen or blank. What now?**
Use **Extensions ▸ Shiny Claude ▸ Restart**, or press **Ctrl+\\** then **B**, which works even
when the chat itself won't respond. More fixes are in
[When something goes wrong](docs/UserGuide.md#when-something-goes-wrong).

## Getting help

- **Found a bug?** [Open a bug report](../../issues/new?template=bug_report.yml). The
  quickest route to a fix is to click **⚙ ▸ About ▸ Mechanic's log ▸ Copy** soon after
  the problem and paste it in. The log has no message text, but it does have folder
  paths, session ids and tab settings, so read it over before you post it.
- **Have an idea?** [Request a feature](../../issues/new?template=feature_request.yml).
- **Found a security problem?** Please don't open a public issue. See [SECURITY.md](SECURITY.md).

More in [SUPPORT.md](SUPPORT.md).

## Privacy

ShinyClaude sends nothing anywhere itself. Your conversations go to Anthropic through
the Claude Code CLI, exactly as they would in a terminal, under your own account and
its settings. The **⚙ ▸ Privacy** page can switch off the CLI's telemetry, error
reporting and other non-essential traffic, and explains where to change whether your
chats may be used for model training (a setting on your Claude account).

A tab you switch to **GitHub Copilot** sends its messages and code to GitHub instead,
under your Copilot account and GitHub's terms; ⚙ ▸ Privacy's switches are Claude Code's
and don't apply to it. The first Copilot tab also downloads the Copilot runtime from
GitHub's releases. Claude tabs never touch GitHub.

Two things are off until you use them. **Claude in Chrome** (⚙ ▸ Visual Studio) lets Claude
use your Chrome through Anthropic's extension: what it reads in a page goes to Anthropic like
the rest of the conversation. **Old jobs ▸ From claude.ai…** fetches a session you started on
claude.ai, only the one you pick in Claude Code's own picker.

---

<p align="center"><i>Aim to misbehave, responsibly. Keep flyin'.</i></p>

<sub>ShinyClaude is an independent extension. It isn't made by or affiliated with
Anthropic, GitHub or Microsoft. Claude and Claude Code are trademarks of Anthropic.
GitHub and GitHub Copilot are trademarks of GitHub. Visual Studio is a trademark of Microsoft. Firefly is a trademark of its respective owners,
and the theme here is an affectionate fan tribute.</sub>
