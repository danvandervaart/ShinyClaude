# Changelog

What's new in each release of ShinyClaude. Download any release from the
[Releases](../../releases) page, or get updates through the
[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Keep-Flying.ShinyClaudeVS).

## 1.0.43 — 21 December 2026

ShinyClaude is back on the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Keep-Flying.ShinyClaudeVS)
as a new listing, and this release goes with it. It has the same features as 1.0.42.

- **New name on the Marketplace:** *ShinyClaude: agent chat for Visual Studio*. The
  listing and the extension now say plainly that ShinyClaude is an independent extension,
  not made by or affiliated with Anthropic, GitHub or Microsoft.
- **New extension identity.** Visual Studio sees 1.0.43 as a different extension from
  1.0.41 and 1.0.42, so it won't update them. **If you installed 1.0.41 or 1.0.42,
  uninstall it first** (Extensions ▸ Manage Extensions ▸ Installed ▸ ShinyClaude ▸
  Uninstall, then restart Visual Studio), then install 1.0.43. Your conversations,
  settings and tabs are kept. From 1.0.43 on, updates arrive through the Marketplace.

## 1.0.42 — 17 December 2026

### New: GitHub Copilot as a second engine

Any tab can now run on **GitHub Copilot** instead of Claude Code, with the same chat. Claude
and Copilot tabs sit side by side. Switch a tab with **⋯ ▸ Change engines**. See
[GitHub Copilot tabs](docs/UserGuide.md#github-copilot-tabs) in the User Guide.

- **The same chat on Copilot:** streaming replies, tool cards, permission prompts in every
  permission mode (with **Always allow**), plan mode, questions, Stop, **Standing by**,
  withdrawing a waiting message, and **Second thoughts** (edit your last message).
- **Your Copilot plan's models:** on a Copilot tab the model menu lists the models your
  plan has (Claude, GPT and others), and the effort menu the levels each one takes. If a
  tab starts on a model your plan doesn't have, it uses the closest one and says which.
- **Hold and Fuel:** Hold reads Copilot's context window; Fuel shows your Copilot premium
  requests used this month (for example **PR 21%**).
- **⚙ ▸ Account** has a **GitHub Copilot** section beside Claude's: who's signed in, the
  plan, premium requests with the reset date, **Sign in** and **Refresh**.
- **View ▸ Shiny Claude ▸ Reauthorize GitHub Copilot** signs Copilot in (the Claude entry
  is now **Reauthorize Claude Code**).
- **Old jobs, replay and Ship's record** work on Copilot conversations; Old jobs marks them
  **Copilot ·** and resumes them in a Copilot tab.
- **Side questions (btw)**, the **Engine room** (the GitHub Copilot CLI's own terminal, on
  the same conversation), the **Cortex link** (Visual Studio tools), **⚙ ▸ Comms**, and
  **Ship's log** / **Rewind code to here** all work on Copilot tabs.
- **Slash commands on Copilot tabs:** /compact, /clear, /model, /context, /usage and /help.
  Claude Code's own commands say they're Claude-only instead of going to Copilot as text.
- **What you need:** a GitHub Copilot plan, the GitHub Copilot CLI to sign in
  (`winget install GitHub.Copilot`), and the .NET 10 runtime. The first Copilot tab
  downloads the Copilot runtime from GitHub once (about 100 MB, checksum verified).
- **Privacy:** a Copilot tab sends your messages and code to GitHub, under GitHub's terms.
  Claude tabs are unchanged.

### New: telling tabs apart

- **Each tab has its own colour**, the same every time for the same crew name, shown as a
  bar under the tab.
- **The message box shows whose it is:** the colour of the tab in front down its edge, a
  nameplate above it with the tab's name and engine (for example
  **● Kaylee Frye · GitHub Copilot**), and **Message Kaylee Frye…** as its hint.

### Improvements

- **Tabs are easier to hit:** more padding around the name, and a minimum width so a tab
  never shrinks to an unreadable sliver.
- **When the tabs don't fit** (a narrow window, or many tabs), the tab strip turns into one
  dropdown showing the tab in front. It lists every agent and can close one, and the tabs
  come back when there's room again.
- **Clicking a tab's crew badge just picks the tab**, like a click anywhere else on it.
- **Notifications name the tab:** a Windows notification now starts with the tab's name,
  so you can tell which conversation landed even when Windows shows only the message.

### Under the hood

- Visual Studio SDK build tools updated to 18.13. The extension keeps WebView2 1.0.3967.48,
  the version Visual Studio itself provides.
- The VSIX grew to about 10 MB, for the Copilot engine's libraries. The Copilot runtime
  itself isn't in the VSIX.

## 1.0.41 — 4 December 2026

The first public release on GitHub.
