# Changelog

What's new in each release of ShinyClaude. Download any release from the
[Releases](../../releases) page, or get updates through the
[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Keep-Flying.ShinyClaudeVS).

## 1.0.47 — 25 December 2026

- **See at once whether the AI is on.** The first line of **Extensions ▸ Shiny Claude** says how the
  AI you chose for new tabs is doing: on, signed out or not installed, with a green, amber or grey dot
  in front. Click it to open Set Up AI.
- **About Shiny Claude** is in the menu and under ⚙: the version, What's new, the user guide, the
  third-party notices and the web site.

## 1.0.46 — 24 December 2026

- **The menu has the new logo too**, sharp at 100, 150 and 200% scaling.

## 1.0.45 — 24 December 2026

- **The Shiny Claude menu is under Extensions.** It moved from **View** to
  **Extensions ▸ Shiny Claude**, where Visual Studio keeps the menus of its extensions. The
  keyboard shortcuts are the same.
- **Set Up AI, one place for both AIs.** **Extensions ▸ Shiny Claude ▸ Set Up AI...** shows
  Claude and GitHub Copilot side by side: whether each is signed in, on which account and plan,
  with **Sign in** or **Reauthorize** beside it. Pick the one new tabs should use. It replaces
  the two Reauthorize commands in the menu and the sign-in card in the chat.
- **Changing accounts is gentler.** Tabs that are busy finish what they're doing before they go
  over to the new account, and cancelling a sign-in restarts nothing.
- **Fuel panel:** GitHub Copilot's premium requests are shown as the monthly figure they are, and
  each AI has its own Refresh and Reauthorize.
- **A new logo:** the ship in the bowler hat now carries a chat bubble.
- **New Copilot tabs start on Auto,** Copilot's own pick. The default model you set for new tabs is
  meant for Claude, and is often not on a Copilot plan or costs several premium requests a message.
  Ultracode is Claude Code's too: it's off on a Copilot tab, and follows your default again when the
  tab goes back to Claude.

### Fixes

- Claude Code or the GitHub Copilot CLI, installed while Visual Studio is open, is found without
  restarting Visual Studio.
- Signing in to Claude, or updating Claude Code, from a Copilot tab runs Claude Code's program, not
  Copilot's.
- An error reading the Copilot plan leaves out only the plan; you still see who is signed in.

## 1.0.44 — 22 December 2026

A big one: everything Anthropic's own Claude Code extension for VS Code can do that ShinyClaude
couldn't, and a few things it can't. See the [User Guide](docs/UserGuide.md) for each.

### New: review and control Claude's changes

- **Change it before it lands.** On a Claude tab, **View diff** on a permission prompt opens
  the change in Visual Studio's compare window with the right-hand side editable. Fix what you
  want there, click **Allow**, and your version is what gets written.
- **Keep or reject each change.** When one edit makes several separate changes, the prompt
  shows each with **Kept** over it; click to reject one, and Allow writes only the rest.
- **Comment on a plan, line by line.** A speech bubble beside every line of a plan opens a
  comment box; **Keep planning** sends each comment under the line it's about. **Open in VS**
  opens the plan as a Markdown document.
- **Review all changes:** under ⋯ ▸ Ship's log, every changed file's diff in one card, with
  Open in VS and Revert on each.

### New: richer replies

- **Diagrams:** Mermaid diagrams in a reply are drawn, with **Show source** and **Copy SVG**.
- **Maths:** LaTeX formulas are typeset (prices like "$5 and $10" stay as they are).
- **Copy** a whole reply (as Markdown) from its corner, or with `/copy`.
- **Bookmarks:** mark a reply from its corner; `/bookmarks` or ⋯ ▸ Marked passages lists them
  and takes you back. They stay with the conversation.
- **Quote / Ask aside:** select text in a reply to quote it into your message, or to ask a
  side question about it.

### New: conversations and tabs

- **A true /btw:** on a Claude tab, side questions now go to Claude Code's own `/btw`. It reads
  the whole conversation, answers without adding to it, costs little, and remembers your earlier
  side questions, so follow-ups work.
- **`/fork`** (⋯ ▸ Fork in the road): a new tab that carries on from the conversation so far,
  to try another way. The original stays as it was.
- **Try again** on a turn that failed; **Send now** on a waiting message (stops the current
  work, and your message goes next).
- **A blue • on a tab** whose reply landed while you were in another one.
- **Carry on:** a tab that comes back after Visual Studio closed mid-turn offers to carry on, or
  does it by itself (⚙ ▸ Chat ▸ Keep flying).
- **Fold the work** (⚙ ▸ Chat ▸ Batten the hatches, or `/focus`): thinking and tool rows arrive
  folded, so the chat reads as your messages and Claude's replies.
- **Old jobs:** Active / Archived / All, archive and auto-archive after quiet days, groups with a
  filter, and delete. **From claude.ai…** brings over a session you started on claude.ai.

### New: jobs and tools

- **Stop one background job** from the jobs list; the rest carry on.
- **Run in background:** a long command or helper agent gets a **Background** button once Claude
  Code allows it (after it has run a while), and goes on in the background while Claude continues.
- **MCP servers:** ⚙ ▸ MCP servers ▸ **Add a server…** (a command or a URL, kept for you, the
  project, or all your projects) and **Remove**. An idle tab picks the change up at once.
- **Plugins:** a new ⚙ ▸ Plugins page: your installed Claude Code plugins with On/Off and
  Uninstall, and a search of your plugin marketplaces with **Install**.
- **The Output window for Claude:** with the Cortex link on, Claude can read a pane of VS's
  Output window (a build log, the debugger's output). It asks first, since output can hold secrets.
- **Claude in Chrome:** ⚙ ▸ Visual Studio ▸ Long-range scope lets Claude use your Chrome, with
  Anthropic's Claude in Chrome extension, to test a web app or read its console. A **Scope
  @browser** chip under the message box, `@browser` in the @ list, `/chrome`, and **Get the
  extension**. Off until you switch it on. A tab whose Claude was already running connects
  Chrome with its first `@browser` message, with no restart: the message waits a few seconds.
  If the extension isn't in Chrome, a question card offers **Install in Chrome** (the message then
  goes by itself once it's in) or **Send without Chrome**, then **Submit**; **Skip** keeps the message.
- **Reconnect a failed MCP server in place:** Claude now knows that ⚙ ▸ MCP servers ▸
  **Reconnect** restarts a server that failed or dropped out, and points you there instead of
  to a new tab.
- **Sessions know their own solution:** every Claude Code session on the computer sees the
  others, whichever Visual Studio they run in. Each tab's session name now carries the open
  solution (Kaylee Frye (NetDoc)), and Claude leaves another solution's sessions alone unless you
  bring them up, and doesn't act for them without your OK.

### Fixes

- **F5 works again for anyone building ShinyClaude:** the Marketplace name's colon broke the
  Visual Studio SDK's deploy to the Experimental instance.
- A screen reader reads a formula once and a diagram by its label.

### Under the hood

- Bundled: KaTeX 0.19.1 (maths, with its fonts) and Mermaid 12.4.1 (diagrams; it loads the
  first time a diagram needs it). The VSIX grows by about 2.5 MB (to 11.8 MB).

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
