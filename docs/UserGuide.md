# Shiny Claude — User Guide

Shiny Claude puts Claude Code inside Visual Studio as a chat window. You ask in plain words, Claude reads and changes your code, and you stay in charge of what it's allowed to do.

> **Tip:** Every picture in this guide is the real chat window. Your colours may differ if you picked another theme.

## Getting started

**Open the chat:** in Visual Studio, go to **Extensions ▸ Shiny Claude ▸ Launch**, or press **Ctrl+\\** and then **L** (see [Keyboard shortcuts](#keyboard-shortcuts)). The first time, it opens as a tab beside Solution Explorer; like any tool window, you can dock it anywhere.

**Sign in the first time:** if Claude Code isn't signed in on this computer, **Set up AI** opens over the chat. (You can open it any time: **Extensions ▸ Shiny Claude ▸ Set Up AI...**)

1. On Claude's card, pick **Claude subscription** (Pro, Max, Team or Enterprise) or **Anthropic Console** (pay per use), and click **Sign in**.
2. A terminal opens under it and your browser asks you to approve. When you're signed in, the terminal closes by itself.
3. The card now says who's signed in. Click **Use Claude**. Every tab uses the same sign-in.

To use GitHub Copilot instead, sign in on its card and click **Use GitHub Copilot** (see [GitHub Copilot tabs](#github-copilot-tabs)).

**Is it on?** The first line of **Extensions ▸ Shiny Claude** says so for the AI your new tabs open on: a green dot and **AI is on: Claude Code**, or an amber one and **Sign in to Claude Code** or **Claude Code is not installed**. Click it to open **Set up AI**.

**Which folder does Claude work in?** The folder of the open solution. If the chat opened before the solution finished loading, it moves to the solution folder by itself.

## A quick tour

![The chat window](screenshots/overview.png "The chat window")

- **Tabs** (top left): each tab is its own conversation. **+** opens another one.
- **Folder** (top right): where this tab's Claude is working.
- **Hold**: how full this conversation is (Claude's memory); click it to make room (see [Hold](#how-full-is-claudes-memory-hold)).
- **Fuel**: how much of your Claude plan's usage limits you've used; click it for your account and the limits. With an API key it shows the session cost instead.
- **⋯ Captain's orders**: things you can do with this tab (new conversation, clear screen, code changes, old conversations, terminal, find).
- **The speaker**: sound effects on or off with one click. Sound starts off (the speaker is struck through); click it to turn sound on, and it stays on from then on.
- **⚙ Ship's systems**: settings.
- **The pill** (above the message box): what Claude is doing right now. While it works there's a **■ Full stop** button on it. When Claude needs an answer from you it says **Captain, need your say-so** and what for (a permission, a question, a plan); click it to go to the card.
- **The message box**, and under it the **console strip**: the paper clip to attach a picture, **Cargo** (send things from Visual Studio), **btw** (a side question), **Model**, **Effort**, **Perms** and **Send**.

## Chatting with Claude

- Type in the message box and press **Enter** to send. **Shift+Enter** starts a new line.
- You can send another message while Claude is still working; it waits its turn (see **Standing by** below).
- To stop Claude, click **■ Full stop** on the pill or press **Shift+Esc**.
- When a reply finishes you'll see **✳ Landed in 48s · 1.8k tokens · Mon 26 Oct, 07:42** under it: how long it took, and when it landed (in your Windows date and time format). A stopped reply says **■ Full stop after …** instead, and one that failed says **✗ Crash landing (Turn failed) after …**, with the reason in red above it.
- **Try again:** a turn that failed (Claude overloaded, the connection lost) has a **↻ Try again** button on that line. It sends the same message again, pictures too.
- If Claude Code can't get through to Claude (no connection, or the service is busy), the pill says **Cortex is jammed** with the attempt number and when it tries again. It keeps trying by itself.
- The chat follows the newest line while Claude writes. Scroll up to read something and it stays put; **↓ New waves (Jump to latest)** takes you back down.
- Closing a tab, **Fresh start** or `/clear` while Claude is working asks first. Typing `/cl` and pressing **Enter** fills in `/clear` rather than running it: type it out in full, or click it in the list, to start over.

**Standing by (messages that wait their turn).** A message you send while Claude is working waits in a **Standing by** strip over the message box until Claude reads it: between two of its steps, or when it finishes what it's doing. Then it moves into the conversation, where Claude took it in. Until then you can still change your mind: **✎** puts it back in the message box to edit, **×** withdraws it. If it's too late (Claude has just read it), the chat says so. If the tab's Claude stops before it reads them (it crashed, or you started over), waiting messages come back in the message box. **■ Full stop** leaves them waiting: they go next. **Send now** (the arrow on the first waiting message) does exactly that in one click: it stops what Claude is doing, and your waiting messages go next, in order.

![Two messages waiting their turn](screenshots/queue.png "Standing by: messages Claude hasn't read yet")

**Second thoughts (edit your last message).** Once Claude has answered, your last message has a small **✎ Edit**. It takes that message back, together with everything Claude said and did after it, and puts the message back in the box so you can change it and send it again. Claude forgets the old version as if you'd never sent it. It asks first. Files Claude changed stay as they are: use **Ship's log** or **Rewind code to here** to put those back. It works on a conversation you've reopened too. Both switches are in ⚙.

**The message box grows as you type.** Drag its top edge to make it bigger or smaller (it remembers). Double-click the edge to put it back to normal.

![Writing a longer message](screenshots/composer.png "The message box grows with your text")

**Bring back an earlier message:** with the box empty, press **↑**. Keep pressing to go further back, **↓** to come forward again.

**Each tab keeps its own draft.** Half-written text (and attached images) stay with their tab when you switch away.

**Pictures:** click the paper clip, paste a screenshot straight into the box (**Ctrl+V**), or drag an image file onto the chat.

**Quote, or ask about, part of a reply.** Select some text in the conversation and two buttons pop up over it: **Quote** puts it in the message box as a quote (`> …`), ready for you to say what you think of it; **Ask aside** opens a side question (below) with the quote already in it.

![Quote and Ask aside over selected text](screenshots/quote.png "Select text in a reply: Quote or Ask aside")

**By the way…** to ask something quick while Claude is busy, without adding it to the conversation, click **btw** under the message box (or type `/btw`). The box turns violet. Type your question and press **Enter**. The answer appears in a panel above the box, Claude keeps working on the main job, and nothing is saved. Claude can't use tools for these, so it answers from what's already in the conversation, and it keeps its thinking short so the answer comes quickly. On a Claude tab this is Claude Code's own `/btw`: it asks the tab's Claude directly, costs little, and remembers your earlier side questions in this conversation, so you can ask a follow-up ("and which line?"). Until it does, the panel shows how long it's been and roughly how much Claude has thought so far. A new question replaces one that's still being answered, and the panel says so. Press **Esc** or click **btw** again to go back to a normal message, and **Esc** again (or **×**) to close the answer. `/btw your question` asks in one go.

**Long jobs:** if a reply takes more than 20 seconds, Wash's dinosaurs come out for a stroll along the bottom of the chat. They leave when the answer lands.

![The dinosaurs during a long reply](screenshots/dinos.png "Still working…")

## Telling Claude which files to look at

### @ mentions

Type **@** and part of a file name. A list of matching files from your project appears. Use **↑ ↓** to pick one and **Tab** or **Enter** to put it in your message. Claude reads those files with your question.

![Picking a file with @](screenshots/mention.png "Type @ and part of a name")

### Drag and drop

Drag files or folders from Windows Explorer onto the chat. Pictures are attached; other files are added to your message as @ mentions. A link dragged from your browser goes into the message box.

![Dropping files on the chat](screenshots/drop.png "Drop files anywhere on the chat")

### Cargo (Send to)

The **Cargo** button sends things from Visual Studio:

| Item | What it does |
|---|---|
| **File location + selection** | Adds the file you're in (and the selected lines) to your message. |
| **Build errors** | Sends the errors from the Error List and asks Claude to fix them. |
| **Output window** | Adds the text you selected in the Output window (or its last lines) to your message. |
| **Pending changes (review)** | Asks Claude to review everything you haven't committed yet (git or SVN). |
| **Debugger exception** | When you're stopped on an exception, sends it with the stack trace. |

![The Cargo menu](screenshots/cargo.png "Cargo: send things from Visual Studio")

The same items are on the code editor's right-click menu: **Send to Shiny Claude ▸ …**. **File location + selection** has a key of its own too: **Ctrl+\\**, then **F**.

With no tab open, Send to opens one first. **Build errors**, **Pending changes** and **Debugger exception** go to Claude straight away; while the tab's conversation is in the terminal (**Engine room**), they wait and go once you're back in the chat.

### From Solution Explorer

Right-click any file, folder, project, solution folder or the solution itself (or several at once) and choose **Send to Shiny Claude**. They're added to your message as @ mentions.

## Visual Studio's editor and builds

Nothing from the editor goes with your messages unless you send it: to show Claude a file or the lines you've selected, use **Cargo ▸ File location + selection** (or **Ctrl+\\, F**).

### Unsaved files (Batten down)

Claude reads files from disk, not from Visual Studio's editor, so changes you haven't saved are invisible to it. **⚙ ▸ Visual Studio ▸ Batten down (Save before send)** decides what happens when you send a message while files in the tab's folder (or its Cargo bays) have unsaved changes:

- **Ask**, to begin with: a **Loose cargo** strip above the message box names the files. **Save and send** saves them first, **Send as is** sends without saving, and **×** or **Esc** keeps the message in the box.
- **Save**: they're saved every time, without asking. A line in the chat says which ones.
- **Off**: nothing is saved or asked.

![Batten down asking about unsaved files](screenshots/battendown.png "Loose cargo: files with unsaved changes")

![Batten down and Hull breach alarm in the settings](screenshots/editorrows.png "⚙ ▸ Visual Studio: the editor's settings")

### When a build fails

When a build fails and the tab in front isn't busy, a **Hull breach** card offers the errors to Claude. **Send 3 build errors to Claude** sends what's in the Error List, as **Cargo ▸ Build errors** does; **Not now** folds the card away. If the next build goes through, the card folds by itself. **⚙ ▸ Visual Studio ▸ Hull breach alarm (Build failures)** switches the cards off.

![A failed build, offered to Claude](screenshots/buildcard.png "Hull breach: a failed build's errors, one click from Claude")

## Reading Claude's replies

**File names are links.** When Claude mentions a file, like `OrderService.cs:42`, click it to open the file in Visual Studio at that line. A path in `code` style is a link when it's the whole of the code.

**Web links open in your browser**, and the chat stays where it is. A picture from the web isn't loaded into the chat: it shows as a link with a picture icon and the site's name, and opens in your browser when you click it.

![File names and web links in a reply](screenshots/links.png "Click a file name to open it in Visual Studio; web links open in your browser")

- **Tool rows** show what Claude did: a spyglass for Grep, a cargo manifest for Read, Kaylee's wrench for Edit, the little Serenity for Bash (on its permission prompt too), and so on. Calls that come one after another share a panel, a row each; something else in between (a reply, thinking, a question) starts a new panel. Several calls of the same tool in a row fold into one line, like **Read · 3 files · OrderValidator.cs, OrderService.cs, …**; click it to see each one. Click a row to see the details.
- A row is quiet once its call has gone through. A spinning ring means it's still running; a red ring and a red edge mean it failed (it stays folded like the others). A row appears as soon as Claude starts the call, so a long file write shows before it's finished.

![Tool rows](screenshots/toolrows.png "A panel per run of calls: three Reads folded into one line (opened here), and a failed Edit")

- **Code blocks** have a **Copy** button in the corner.
- **Copy a whole reply:** point at a reply and a small **Copy** button shows at its bottom right. It copies the reply as Claude wrote it, in Markdown. `/copy` copies the newest reply.
- **Bookmarks:** beside Copy is a bookmark. Click it to mark a reply you'll want again; marked replies keep a coloured edge. `/bookmarks` (or **⋯ ▸ Marked passages**) lists this conversation's bookmarks by their first words, and a click takes you back to the reply. They're kept with the conversation, so a tab reopened next time, or the same conversation picked from **Old jobs**, still has them.
- **Diagrams:** when Claude draws a diagram in Mermaid (a ```` ```mermaid ```` block), it shows as the drawing. **Show source** shows the text behind it, and **Copy SVG** copies the drawing. The first diagram in a session takes a moment longer while the drawing library loads. One that can't be drawn says so and shows its text.
- **Maths:** formulas Claude writes in LaTeX are shown as maths: `$…$` or `\(…\)` within a sentence, `$$…$$` or `\[…\]` on a line of their own. Prices like "$5 and $10", and anything in code, stay as they are. Copy still gives you the LaTeX.

![A reply with maths, a diagram and a bookmark](screenshots/rich.png "Maths and a Mermaid diagram drawn in the reply; Copy and the lit bookmark at its corner")
- **Thinking** rows are open, however long they get, because Claude Code sends Claude's notes between steps as thinking. Click a thinking row's heading to fold it.
- **Batten the hatches (fold the work):** for a conversation that reads as just your messages and Claude's replies, switch on **⚙ ▸ Chat ▸ Batten the hatches**, or type `/focus`. Thinking and tool rows come in folded, and whatever is open folds away; a click still opens any of them. `/focus` again switches it off.

### Find in chat

Press **Ctrl+F** (or **⋯ ▸ Search the logs**) and type. Every match is highlighted, in folded cards too (going to one opens its card). **Enter** goes to the next one, **Shift+Enter** to the previous one, **Esc** closes the search.

![Finding text in the chat](screenshots/find.png "Ctrl+F finds text in this tab")

### The duty roster (Claude's task list)

On a bigger job Claude can keep a task list as it goes. While it works, the list is pinned above the message box as the **Duty roster**: a ticked ring for done, a half-filled ring for the one Claude is on now (worded as it's going, like "Running the tests"), a dashed ring for still to do, and "Tasks 2/5 done" in the header.

- Click the header to fold the list to that one line. It stays folded, in every tab, until you open it again.
- It goes away when the reply lands. If there's work left on the list, it's back with your next message; a list that's all done is put away.
- **⚙ ▸ Chat ▸ Duty roster** switches it off.

![The duty roster above the message box, and a crew report in an Agent card](screenshots/roster.png "Duty roster: what Claude is on now. Crew report: what its helper agent did")

Claude Code decides whether Claude keeps a list. Measured on Claude Code 2.1.310: the 4.x models (Sonnet 4.6, Opus 4.7, Haiku 4.5) have the task tools; the 5.x models don't, unless you add `"CLAUDE_CODE_ENABLE_TODO_TOOLS": "true"` to the `env` block of Claude Code's settings (`%USERPROFILE%\.claude\settings.json`, for example), or set that environment variable before Visual Studio starts. A change reaches each tab when its Claude next starts.

### Crew reports (what a helper agent is doing)

When Claude sends a helper agent off on part of the job (an **Agent** row), the row shows the agent's own tool calls as it makes them: a spinning ring while one runs, a red ring if it fails, nothing once it's done. While the row is folded, its header says which call is running now and how many so far, like **Read · 3 calls**; open the card for the list and the tokens the agent has used. An agent working in the background keeps reporting into its card after the reply has landed. **⚙ ▸ Chat ▸ Crew reports** hides them.

## When Claude asks you something

**Permission prompts.** Before Claude runs a command or changes a file (depending on your Perms setting), it asks. Click **Allow** or **Deny**.

- **Always allow** shows when Claude Code can remember your answer. The line above the buttons says what it keeps: for example the rule `Bash(dotnet test *)` saved for this project (in `.claude\settings.local.json`), or Perms switched to **Kaylee's got it** (Accept Edits) for this session. Claude won't ask about calls like that one again, so there's no need to switch Perms to **Off the grid** (Bypass) to stop the questions. A rule or folder kept "for this session" lasts until the tab's Claude Code starts again (after the terminal, for example); then it asks once more.
- **Deny with reason…** opens a box: say why not, or what Claude should do instead, and press **Enter** (**Esc** closes the box). Claude gets your words as the answer and carries on from there. A reason typed in the box goes with **Deny** too.
- **View diff** (when Claude wants to change or create a file) opens the change in Visual Studio's compare window before you answer: the file as it is now on the left, the file as it would be on the right, the whole file, not just the lines on the card. Nothing changes until you click **Allow**. If the file has changed since Claude looked at it, the chat says why it can't show the diff.
- **Change it before you allow it.** On a Claude tab, the right-hand side of that compare window can be edited: fix a name, drop a line, add what's missing. Then click **Allow**, and your version is what gets written, not Claude's. The card says **with your edits**. You don't need to save the right-hand side first. (GitHub Copilot tabs show the diff to look at only.)
- **Keep some of the changes.** When an edit makes two or more separate changes, the card shows each one with **Kept** over it. Click it to **reject** that change: its new lines are struck through and the old ones come back. **Allow** then writes only the changes you kept. Reject them all and the card asks you to use **Deny** instead. Edits you make in the compare window win over the card's choices.

![An edit with two changes, one rejected](screenshots/hunks.png "Change 1 rejected (struck through), change 2 kept: Allow writes only the kept one")

![A permission prompt](screenshots/permission.png "Claude asks before running a command")

![Deny with reason](screenshots/permission-reason.png "Tell Claude why not, or what to do instead")

![A file change with View diff](screenshots/permission-diff.png "View diff: the change in Visual Studio's compare window")

**Questions.** Sometimes Claude needs a decision. Pick an option (or type your own answer) and click **Submit**, or **Skip**.

![Claude asking a question](screenshots/question.png "Pick an answer and Submit")

**Plans.** In plan mode, Claude shows a plan first. **Approve** lets it start, **Approve + accept edits** lets it start without asking about each file change, and **Keep planning** sends it back with your notes.

- **Comment on a line:** point at any line of the plan (a step, a heading, a paragraph) and click the speech bubble beside it. A comment box opens under that line. **Keep planning** then sends Claude every comment under a quote of the line it's about, plus anything in the box at the bottom, and says how many comments go with it. If you approve with comments still unsent, the card checks with you first: an approval can't carry words to Claude.
- **Open in VS** opens the plan as a Markdown document in Visual Studio, to read beside your code.

![A comment on a plan step](screenshots/plancomments.png "A comment under step 3; Keep planning counts it")

Once you've answered, the card folds into a one-line summary. Click the line to see the card again.

> **Tip:** if Visual Studio is in the background when Claude needs you, the taskbar button flashes and Windows shows a notification. Click it to jump straight back to that tab.

## Model, effort and permissions

The chips on the console strip change how Claude works. Changes apply straight away, even mid-conversation.

- **Model**: which Claude model answers. The top of the list is always the latest; you can also pick a specific version. On a GitHub Copilot tab the list is your Copilot plan's models instead (see [GitHub Copilot tabs](#github-copilot-tabs)).
- **Effort**: how hard Claude thinks. Higher is more thorough but slower. The list only shows the levels your model supports. A model with no effort setting (such as Haiku) shows n/a and keeps your level for the next model. A new level applies from Claude's next step, even in the middle of a reply.
- **Reaver chase (Ultracode)**, the row under the effort levels, switches on Claude Code's dynamic workflows for every task, on top of the level you picked (only for models that have it). While it's on the row is ticked and the chip says so after the level: **High · Ultracode**, or **Full burn (High) · Reaver chase** in a wider window. Click the row again to switch it off. It lasts for the tab's conversation, through a trip to the terminal too; **Fresh start** begins again with your standing orders (below).

![The effort menu, with Ultracode on](screenshots/effort.png "Effort: the levels this model has, and Reaver chase (Ultracode) on top")

- **Perms**: how much Claude may do without asking:

| Setting | Meaning |
|---|---|
| **By the book** (Default) | Asks before every change or command. |
| **Mal's plan** (Plan) | Read-only: Claude looks around and writes a plan, nothing else. |
| **Autopilot** (Auto) | Goes ahead with most things, asks about risky ones. |
| **Kaylee's got it** (Accept Edits) | Edits files without asking, still asks about commands. |
| **Off the grid** (Bypass) | Never asks. The chip turns blue so you don't forget. |

![The permissions menu](screenshots/chips.png "Perms: how much Claude may do on its own")

A new tab starts in the mode Claude Code's own settings give the folder. A project's settings can't start it in **Off the grid** or **Autopilot**, though: as in Claude Code itself, only your own settings (or a standing order, below) can.

**Standing orders (Make default for new tabs):** the last row of the Model, Effort and Perms menus makes this tab's setting the one new tabs start with. That goes for **+** and **Old jobs**; a **Fresh start** keeps the tab's own model, effort, Ultracode and permissions. The row is ticked when the tab's setting already is the standing order. **⚙ ▸ Tabs & folders** sets them too: a list each for the model, the effort and the permissions, and the Ultracode switch. The first entry of each list is the built-in default (Opus, high effort, and the permission mode Claude Code's own settings give the folder); **Reset all** goes back to those.

- The Model row keeps a name such as **Opus**, so new tabs move on to the next Opus when it comes out. A specific version you picked stays pinned.
- The Effort row keeps Ultracode (**Reaver chase**) along with the level when it's on.
- A permission mode set in the project's own Claude Code settings still comes first. **Off the grid (Bypass)** asks before it becomes the standing order.

## Slash commands

Type **/** at the start of the message box to see every command Claude Code knows. Keep typing to narrow the list, **Tab** fills one in, **Enter** runs it.

![The slash command list](screenshots/slash.png "Type / to see the commands")

A few useful ones:

- **/compact** — squeezes the conversation down so Claude has room again (see the next section).
- **/clear** — starts a fresh conversation in this tab.
- **/model** and **/effort** — show a picker.
- **/terminal** — opens this conversation in the Claude terminal.
- **/copy** — copies Claude's newest reply to the clipboard, as Markdown.
- **/bookmarks** — lists the replies you bookmarked in this conversation.
- **/chrome** — Claude Code's own Claude in Chrome screen (in the terminal): the connection, and reconnecting.
- **/fork** — opens a new tab that carries on from this conversation so far, to try another way (anything you type after `/fork` waits in the new tab's message box). This tab stays as it is.
- **/focus** — folds thinking and tool rows (Batten the hatches), or opens them up again.

A few commands only work in the terminal (like **/mcp** or **/config**); the chat opens the terminal for those by itself.

On a GitHub Copilot tab, **/compact**, **/clear**, **/model**, **/context**, **/usage** and **/help** work the same way. Claude Code's own commands (such as **/mcp**) say they're Claude-only instead of being sent to Copilot as text.

## How full is Claude's memory? (Hold)

The **Hold** chip, at the top beside **Fuel**, shows how much of Claude's memory (its *context window*) this conversation uses. It turns amber at 75% and red at 90%. At 80% the chat also reminds you once.

![The Hold chip and its reminder](screenshots/context.png "Hold: how full the conversation is")

When it's getting full, click **Hold**: it puts **/compact** in the message box. Press **Enter** and Claude summarises the conversation so far and carries on with plenty of room; meanwhile the pill says **Stowing the cargo (Compacting the conversation)**. You can add a note after /compact about what to keep, for example `/compact keep the order validation details`.

A message you'd started typing isn't lost: Hold sets it aside and puts it back in the box once the /compact is done (**Ctrl+Z** brings it back at once).

## Your account and plan usage (Fuel)

A Claude plan (Pro, Max, Team, Enterprise) has usage limits: one for the current session (5 hours) and one for the week. The **Fuel** chip at the top, left of **⋯**, shows the one you've used most, for example **5h 42%** or **7d 91%**. Like Hold, it turns amber at 75% and red at 90%, and at 90% the chat tells you once which limit it is and when it resets.

Click **Fuel** (or open **⚙ ▸ Account**) to see:

- **Ship's papers** (Claude account): the account Claude Code is signed in with, and its plan. **Reauthorize**, beside Claude's **Refresh**, renews the sign-in or changes the account.
- **Fuel**: a bar for the session and one for the week (some plans also have a week for one model), each with when it resets.
- **Reserve tank** (Extra usage): when the plan has extra usage, what's been spent past its limits this month, against the monthly cap. That part is billed. On a Team or Enterprise seat the organization's admin turns it on and sets the cap.
- **Fare so far** (not on Pro or Max): what this tab's conversation has cost, and all tabs together. It's an estimate at list prices, the same number **/cost** shows. A Team or Enterprise seat's organization is billed for what goes past the seat's limits, so it shows there, and with an API key. On Pro and Max nothing is billed per request, so it doesn't.

![The Account & usage panel](screenshots/usage.png "Fuel: your account and the plan's limits")

![The panel for a Team seat](screenshots/usage-team.png "Fuel on a Team seat: the extra usage spent this month, and the session cost")

The numbers come from Claude Code with each reply. Right after Visual Studio starts, on Pro and Max the chip shows **5h —** until a tab's first reply brings a reading (or the last one, if its window hasn't reset yet); on a Team or Enterprise seat it shows the session cost until then. **Refresh** asks again. With an API key there are no plan limits, so the chip shows the session cost instead. **⚙ ▸ Account ▸ Fuel gauge** hides the chip and the 90% reminder.

On a **GitHub Copilot tab**, Fuel reads your Copilot plan instead: the share of the month's premium requests used, for example **PR 21%**. **⚙ ▸ Account** has a **GitHub Copilot** block beside Claude's (first when a Copilot tab is in front) with who's signed in, the plan, a bar for this month's premium requests with the date they reset, a **Refresh** of its own and **Reauthorize** (**Sign in** when nobody is). Refresh works with no Copilot tab open.

## Checking and undoing Claude's changes

### Ship's log

**⋯ ▸ Ship's log** lists every file Claude changed in this tab.

- Click a file to open Visual Studio's compare window: the left side is the file as it was before Claude touched it, the right side is the file now (you can edit it there).
- Click **Revert** to put the file back the way it was before Claude's changes. For a file Claude created, Revert deletes it. It always asks first.
- **No copy — can't revert** means no copy could be taken before Claude's first change: another program had the file locked, or it was changed in the terminal (**Engine room**). Such a file has no Revert, and is never deleted.
- The list and its copies carry on through **Fresh start** and `/clear`, and go when you close the tab.
- **Review all changes** (under the list) shows every changed file's diff in the chat, one under the other, with the lines added and removed in total. Each file has **Open in VS** and **Revert** of its own. A file too big to show, or one that isn't text, says so; open its diff in VS instead.

![Review all changes](screenshots/review.png "Every changed file's diff in one card, with Open in VS and Revert")

![The Ship's log](screenshots/shipslog.png "Every file Claude changed, with Revert; the last one was locked, so no copy could be taken")

### Rewind code to a turn

Once Claude has changed files after a reply, that reply's **✳ Landed in …** line gets a **↶ Rewind code to here** button. It puts every file Claude changed since then back the way that reply left it.

1. Click **↶ Rewind code to here**. A **Come about** card lists the files: put back, deleted (Claude created it later), or left as it is (when no copy could be taken). Click a file to see in Visual Studio's compare window what would change.
2. Click **Rewind** to go ahead, or **Never mind**.

- Only the code goes back; the conversation doesn't. Claude reads the files again before it next edits them, and you can tell it what you did.
- Your own changes to those files since then are undone too. Each file is copied before the rewind, so **↶ Rewind code to here** on the newest reply brings everything back.
- It waits while Claude is working: let the reply land, or press **■ Full stop**, first.
- Changes made in the terminal (Engine room) have no copy, so they can't be rewound. Neither can changes from before a **Fresh start** that moved the tab to another folder, or changes from background jobs, which the chat doesn't see.
- **⚙ ▸ Chat ▸ Come about (Rewind buttons)** hides the buttons.

![Rewinding the code to an earlier reply](screenshots/rewind.png "Come about: the files that go back, before anything changes")

### Review before you commit

**Cargo ▸ Pending changes for review** asks Claude to look over everything you haven't committed and point out problems before it changes anything.

## Tabs and conversations

![Two tabs](screenshots/tabs.png "Each tab is its own conversation; the second one is waiting for an answer")

- **+** opens a new tab (up to 10). Each gets a crew member's name and badge: the first tab is Serenity herself (the little ship), Jayne wears his knitted hat, Mal has his browncoat, Wash his toy T-rex, Kaylee a strawberry, Simon his stethoscope, Book his Bible, and so on.
- The light on a tab shows its state: green is ready, pulsing means working, a slow amber pulse means background jobs are still running, and a steady orange light means it's waiting for your answer. A tab in the background that's waiting for you also gets a **!** after its name, and one whose reply landed while you were in another tab gets a blue light and a **•** after its name until you look at it.
- **×** closes a tab (it asks first while Claude is working there).
- **Each tab has its own colour**, the same one every time for the same crew name: a bar under the tab. The message box wears the colour of the tab in front down its left edge, and a nameplate above it says whose box it is and which engine it's on (for example **● Kaylee Frye · GitHub Copilot**). The box's hint says **Message Kaylee Frye…** too, so a message doesn't go to the wrong agent.
- **When the tabs don't fit** (a narrow window, or many tabs), they don't shrink past a readable size. Instead the strip turns into one dropdown showing the tab in front. Open it to pick any agent, or close one with its **×**. Widen the window and the tabs come back.
- A click anywhere on a tab, its crew badge included, picks it.

**Tabs come back:** close Visual Studio with conversations open, and the next time it starts on that solution the chat reopens them, in the same order and with the same crew names, the first one in front. Each shows its conversation so far and carries on where it left off. Tabs that never got a message aren't kept. A reopened tab starts exactly as it was: the same model, effort, Ultracode and permission mode, **Off the grid (Bypass)** included. They're kept the moment you change them, so a crash doesn't lose them either. **⚙ ▸ Tabs & folders ▸ Reopen tabs when VS starts** switches this off.

- **Carry on:** if Claude was in the middle of something when Visual Studio closed (or crashed), the reopened tab says so and offers **Carry on**, which asks Claude to pick up where it stopped. Switch on **⚙ ▸ Chat ▸ Keep flying (Carry on by itself)** to have it carry on without asking.
- Each solution keeps its own tabs. If the chat opened before the solution, the solution's tabs open when it loads, in place of an empty tab (anything you typed there moves along).
- A conversation that's open in another Claude Code window (a terminal, or a second Visual Studio) stays there. The chat says so, and **Old jobs** brings it back once it's closed there.
- **Reboot the ship** starts over with one empty tab, so a tab that made the chat hang can't do it again. Earlier conversations are in **Old jobs**.

The **⋯ Captain's orders** menu:

| Item | What it does |
|---|---|
| **Fresh start** | A brand-new conversation in this tab, on the same model, effort, Ultracode and permissions. |
| **Clear the decks** | Clears the screen; the conversation carries on. |
| **Search the logs** | Find in chat (Ctrl+F). |
| **Ship's log** | The files Claude changed, with compare and Revert. |
| **Old jobs** | Pick up an earlier conversation from this folder in a new tab; search them, or give one a name. |
| **Ship's record** | Saves this conversation as a Markdown file. |
| **Marked passages** | The replies you bookmarked; click one to go back to it. |
| **Fork in the road** | A new tab that carries on from this conversation so far, on the same engine, model, effort and permissions; this tab stays as it is. Handy for trying a second approach. Same as `/fork`. |
| **Engine room** | Opens this conversation in the Claude terminal. |
| **Reboot the ship** | Restarts everything if the chat gets stuck. |

![The Captain's orders menu](screenshots/orders.png "⋯ Captain's orders")

### Old jobs

**⋯ ▸ Old jobs** lists past conversations in this folder, newest first. Pick one and click **Resume** to carry on where you left off: it opens in a new tab, which first shows the conversation so far. You can type straight away; a message you send waits until the history is in.

- A conversation that's already open in a tab says **open in a tab**, and Resume just switches to it.
- One that's open in another Claude Code window (a terminal, or a second Visual Studio) says **open in another window**, and Resume won't open it until it's closed there (the chat says so): two windows writing one conversation would spoil it.

![Resuming an old conversation](screenshots/oldjobs.png "Old jobs: pick a past conversation")

**Search** with the box at the top: type some words and the list shows every conversation in this folder that has all of them somewhere, in what you wrote or what Claude answered (not in the files it read). Put words in quotes to find them together, like `"guest checkout"`. Each match shows the words around it. Clear the box (or press **Esc**) for the full list again.

![Searching the old conversations, and renaming one](screenshots/oldjobs-search.png "Old jobs: every conversation with those words, the picked one being renamed")

Conversations from GitHub Copilot tabs are listed too, marked **Copilot ·**, and Resume opens them in a Copilot tab.

**From claude.ai…** brings over a session you started on claude.ai (Claude Code on the web). It opens Claude Code's own picker in a console window; nothing is fetched unless you pick one there. Once you close that window, the session is in Old jobs, and **Resume** carries it on in a tab. It needs a claude.ai sign-in.

**Rename** gives the picked conversation a name of its own, so it's easy to find later. Leave the name empty to take it off again. The name is stored with the conversation, so Claude Code's own `/resume` list shows it too.

**Keeping the list tidy:**

- **Active / Archived / All** over the list show the conversations you're still on, the ones put away, or everything, each with how many there are. Search looks through all of them.
- **Archive** puts the picked conversation away; **Unarchive** brings it back. One that's open in a tab can't be archived.
- **Archive conversations quiet for** (under the list) puts away conversations with no activity for 7, 14 (to begin with), 30 or 90 days, or **never**. One you take out of the archive stays out until it's been quiet that long again.
- **Group…** puts the picked conversation in a group (type a new name, or pick one you've used), shown as **▣ Refit** on its row. The group menu over the list shows one group at a time. An empty name takes it out of its group.
- **Delete…** removes the conversation's log from this computer for good, after asking. It can't then be resumed, searched or replayed. Files Claude changed stay as they are. It won't delete one that's open in a tab or in another Claude Code window.

Archive and groups are kept by Shiny Claude only. Claude Code still deletes conversations older than its **Keep transcripts** setting (⚙ ▸ Privacy), archived or not.

### Ship's record (save a conversation)

**⋯ ▸ Ship's record** saves this tab's conversation as a Markdown file: your messages, Claude's replies, its thinking and a one-line note for each tool it ran (not the tools' output). Pick where to save it (it starts in the solution's folder); it then opens in Visual Studio. A message you took back with **✎ Edit** isn't in it.

### Background jobs

Claude can start work that keeps going after its reply (long builds, helper agents, workflows). While that's happening the pill says **Working the problem**. Click the pill to see the list, also while Claude is still answering. When the last one finishes you'll see **Job's done. Let's be bad guys.**

The list shows each job with how long it has run. A workflow lists its agents under each phase ("Find · 2/3 done"), each with a ring: ticked when done, half-filled while working, dashed while queued, red when it failed, with the model, the tokens and tool calls so far, the tool an agent is using now, retries, and the error in full when one fails. A job that has been quiet for five minutes says it may be stuck.

![The background jobs list, opened from the pill](screenshots/jobs.png "Working the problem: a workflow's agents, phase by phase")

Background jobs run inside the tab's Claude process: **Fresh start**, `/clear`, the **Engine room** or closing the tab stops them, so those ask first. So does closing Visual Studio while a tab is working or has jobs out.

- **Stop one job:** each running job in the list has a stop button. It stops just that job (a dev server, say); Claude and the other jobs carry on.
- **Run in background:** a command or helper agent that keeps Claude waiting (a dev server that never ends, a long build) gets a **Background** button on its row once it has run a while (Claude Code offers it after 15 to 25 seconds, as the terminal's Ctrl+B does). Click it and the command goes on in the background, Claude carries on with the rest, and it hears when the command is done. It then shows in the background jobs list, with its own stop button. Claude tabs only.

**The Serenity convoy:** whenever agents are out working (in the background or as part of a reply), Serenity cruises along the bottom of the chat towing one crew tag per agent. Hover a tag to see what that agent is doing. When an agent finishes, its tag gets a ✓ and drops off; when they're all back, Serenity flies on.

![The Serenity convoy](screenshots/convoy.png "Wash is back; Zoë and Jayne are still out")

## The terminal (Engine room)

Some things only work in Claude Code's own terminal. **⋯ ▸ Engine room** (or **/terminal**) opens the same conversation there. Close the terminal with **×** to come back to the chat; anything that happened in the terminal shows up in the chat.

- Start another conversation there (`/clear`, or `/resume` an old one) and the tab follows it when you come back. One that's open somewhere else (another tab, or another Claude Code window) isn't followed: the tab keeps its own, and says so.
- A permission mode you switch to there (**Shift+Tab**) carries over to the chat.
- Files changed in the terminal show in the **Ship's log** as **No copy — can't revert**.
- **Ctrl+J** starts a new line in the terminal's prompt.

On a GitHub Copilot tab the Engine room is the **GitHub Copilot CLI's** own terminal, on the same conversation. What you do there shows up in the chat when you close it.

## GitHub Copilot tabs

Any tab can run on **GitHub Copilot** instead of Claude Code, with the same chat. Claude and Copilot tabs can sit side by side.

**To switch a tab:** **⋯ ▸ Change engines (Switch to GitHub Copilot)**. The tab starts a fresh conversation on Copilot, keeping its effort and permission settings. The model chip reads **Copilot ·** and the model's name. **⋯ ▸ Change engines (Switch to Claude)** takes it back.

**To open new tabs on Copilot:** **Extensions ▸ Shiny Claude ▸ Set Up AI...**, click **Copilot**, then **Use GitHub Copilot**. From then on **+** and the first tab open on it. The tab in front changes too if nothing has been said in it yet; a conversation under way stays where it is.

**What you need:**

- A **GitHub Copilot plan** (Free, Pro, Pro+, Business or Enterprise).
- The **GitHub Copilot CLI**, to sign in and for the Engine room: `winget install GitHub.Copilot`.
- The **.NET 10 runtime**.
- Sign in once: **Extensions ▸ Shiny Claude ▸ Set Up AI...**, then **Sign in** on Copilot's card (or `copilot login` in a terminal). If the Copilot CLI isn't installed, the card says so and helps you get it.

The first Copilot tab downloads the Copilot runtime from GitHub once (about 100 MB); the tab says so while it does.

**What works the same:** streaming replies, tool cards, permission prompts (with **Always allow**), plan mode, questions, Stop, **Standing by** and **Second thoughts**, the **Ship's log** and **Rewind code to here**, **Hold**, **Old jobs**, **Ship's record**, side questions (**btw**), the **Engine room** and the **Cortex link** (VS tools).

**What's different:**

- **Models:** the model menu lists your Copilot plan's models, which can include Claude, GPT and others. A new Copilot tab starts on **Auto**, Copilot's own pick: the model in your standing orders is for Claude tabs. If a model isn't on your plan, the tab runs on the closest Claude model the plan has and tells you which.
- **Fuel** shows Copilot's premium requests (see [Fuel](#your-account-and-plan-usage-fuel)). Every message to Copilot counts against them.
- **Ultracode** is Claude Code's, so it isn't offered.
- **Privacy:** a Copilot tab sends your messages and code to GitHub, under GitHub's terms, not to Anthropic. ⚙ ▸ Privacy's switches are Claude Code's.

> **Tip:** Copilot conversations are kept in `%LocalAppData%\ShinyClaude\copilot-projects`, in the same format as Claude Code's, which is how Old jobs and Ship's record read them.

## Settings

Click **⚙** at the top right. Settings open over the chat, a page at a time: pick one from the list on the left (along the top in a narrow window), or use the arrow keys. **Esc**, the close button or a click outside closes them, and they open again on the page you used last.

![Settings](screenshots/settings.png "⚙ Ship's systems: the Account page")

- **Account**:
  - **Set up AI**: sign in to Claude or GitHub Copilot, and choose which one new tabs open on.
  - For each AI, who's signed in and the plan's usage limits, or the session cost with an API key (see [Your account and plan usage](#your-account-and-plan-usage-fuel)). **Reauthorize** renews that AI's sign-in or changes its account.
  - **Fuel gauge (Usage chip)**: shows or hides the Fuel chip and the 90% reminder.
- **Theme**:
  - The theme: Browncoat (warm dark), Alliance (light), Classic (Visual Studio dark) or Blend in (Visual Studio's own colours, see below).
  - **Text size**: A− and A+.
  - **Sound effects**: the Firefly sound effects (same as the speaker at the top).
  - **Serenity flybys**: Serenity flying across behind the chat every few minutes.
  - **Ship's company (Crew persona)**: Claude's Firefly persona, and what it calls itself and you (see below).
- **Chat**:
  - **Notify when VS is in the background**: the taskbar flash and Windows notification when a reply lands or Claude needs you.
  - **Duty roster (Task list)**: Claude's task list pinned above the message box while it works (see [The duty roster](#the-duty-roster-claudes-task-list)).
  - **Crew reports (Sub-agent activity)**: a helper agent's tool calls inside its Agent card (see [Crew reports](#crew-reports-what-a-helper-agent-is-doing)).
  - **Batten the hatches (Fold the work)**: thinking and tool rows come in folded (see [Reading Claude's replies](#reading-claudes-replies)).
  - **Keep flying (Carry on by itself)**: a tab that comes back after Visual Studio closed mid-turn carries on without asking (see [Tabs and conversations](#tabs-and-conversations)).
  - **Come about (Rewind buttons)**: the **↶ Rewind code to here** buttons on replies (see [Rewind code to a turn](#rewind-code-to-a-turn)).
  - **Second thoughts (Edit last message)**: the **✎ Edit** on your last message (see [Chatting with Claude](#chatting-with-claude)).
  - **Standing by (Queued messages)**: on, a message you send while Claude works waits over the message box until Claude reads it; off, it goes straight into the conversation (and can't be withdrawn).
- **Visual Studio**:
  - **Cortex link (VS tools for Claude)**: lets Claude look at Visual Studio for itself, off unless you switch it on (see below).
  - **Long-range scope (Claude in Chrome)**: lets Claude use your Chrome browser, with Anthropic's **Claude in Chrome** extension installed there, to test a web app or read its console. It uses Chrome's sign-ins, so Claude can reach any site you're signed in to, and what Claude reads in a page goes to Anthropic like the rest of the conversation. Off unless you switch it on. Claude tabs started after that have it from the start; a tab whose Claude was already running gets it with its first `@browser` message, which waits a few seconds while Chrome connects (the chat says so). If the extension isn't in your Chrome yet, the message waits on a question card, which works like Claude's own questions: pick a choice, then **Submit**. **Install in Chrome** opens Anthropic's install page, and once the extension is added and signed in the message goes by itself; **Send without Chrome** sends it now, for Claude to answer without the browser. **Skip** puts it back in the message box. **Get the extension** opens its Chrome Web Store page: click **Add to Chrome** there, and sign it in to the same claude.ai account as Claude Code.
    - While it's on, a **Scope @browser** chip sits beside **Aside** under the message box. Click it to make the message one for the browser (it puts `@browser` in front, and lights up); click again to take it off. Typing `@` offers **@browser** first, too.
    - `/chrome` opens Claude Code's own Chrome screen in the **Engine room**: whether the extension is connected, **Reconnect extension**, and which browser to use.
  - **Batten down (Save before send)**: files with unsaved changes when you send: **Save** them, **Ask** (to begin with), or leave them (**Off**).
  - **Hull breach alarm (Build failures)**: the card that offers a failed build's errors to Claude.
  - **Ship's briefing (VS host prompt)**: what each tab's Claude is told about Visual Studio (see below).
- **Privacy**: whether Anthropic may train on your conversations, what else Claude Code sends, and what it keeps on this computer (see below).
- **Tabs & folders**:
  - **Reopen tabs when VS starts** (see [Tabs and conversations](#tabs-and-conversations)).
  - **New tabs start with**: the model, effort, Ultracode and permissions, with **Reset all** (see [Model, effort and permissions](#model-effort-and-permissions)).
  - **Cargo bays (Extra folders)**: folders outside the solution that Claude may work in (see below).
- **MCP servers**: the MCP servers of the tab in front, with Reconnect and on/off switches (see below).
- **About** (also **Extensions ▸ Shiny Claude ▸ About Shiny Claude**):
  - Your version of Shiny Claude, with **Copy**, and **Open** for what's new, this guide, the third-party notices and the web site.
  - **Claude Code**: the installed version. **Update** installs the newest one: every tab's Claude (side questions too) pauses until the update terminal closes and carries on with your next message.
  - **Mechanic's log (Diagnostics)**: **Copy** puts the chat's recent diagnostics on the clipboard, for a bug report (see [Reporting a problem](#reporting-a-problem)).

### Smuggler's hold (Privacy)

**⚙ ▸ Privacy** gathers what Claude Code sends and keeps, besides the conversation itself (which goes to Anthropic so Claude can answer).

- **Help improve Claude (model training)**: whether Anthropic may train its models on your chats and coding sessions is one setting on your Claude account, changed on claude.ai. **How it works…** (or typing `/privacy-settings` in the chat) opens a window that explains the setting, names the account you're signed in with, and links to its privacy page; **claude.ai…** goes straight there. Shiny Claude can't switch it for you: Claude Code itself only links to that page. The page says which terms apply to the account signed in:
  - **Free, Pro or Max**: the claude.ai setting decides. While it's on, your sessions can be used for training and are kept for 5 years; off, they're kept for 30 days.
  - **Team, Enterprise or an API key**: commercial terms apply, and your sessions aren't used for training unless your organization joined Anthropic's Development Partner Program.
  - **Bedrock, Vertex or another cloud provider**: that provider's terms apply.
- **What Claude Code sends**: three switches, all on to begin with (Claude Code's own behaviour). New tabs get a change at once; an open tab gets it when its Claude restarts (**⋯ ▸ Fresh start**, or the **Engine room** and back).
  - **Usage telemetry**: latency, reliability and usage metrics, never your code, prompts or file paths. Switching it off also stops Claude Code's feature flags, so features Anthropic rolls out gradually can go missing.
  - **Error reports**: details of errors and crashes.
  - **Non-essential traffic**: off covers the two above, plus background updates, release notes, `/feedback` and availability checks. Claude Code then stops updating itself; **⚙ ▸ About ▸ Update** still works.
  - A switch that's already off somewhere else (Visual Studio's environment, or the `env` block of your `~/.claude/settings.json`) shows **Off**, can't be changed here, and says where.
- **Keep transcripts**: how long Claude Code keeps conversations on this computer before deleting them (30 days to begin with). It's `cleanupPeriodDays` in your `~/.claude/settings.json`, so the terminal follows it too; the rest of that file is left as it was. **Old jobs** can only resume what's still kept.
- **Message box history**: **Clear** forgets the messages that **↑** brings back in an empty message box.
- **Stream recording**: says whether `SHINYCLAUDE_RECORD` is copying conversations to disk (a developer setting for building tests; off unless set).
- **Show** goes to the **Visual Studio** page, where **Ship's briefing** and **Cortex link** decide what Claude is told about Visual Studio and what it can look at there.

### Cargo bays (extra folders)

Claude reads your solution's folder without asking, but asks before it reads anything outside it. If your work keeps reaching into other folders (a shared docs repo, a framework's help files), list them under **⚙ ▸ Tabs & folders ▸ Cargo bays** and Claude treats them like the solution folder.

![Cargo bays](screenshots/cargobays.png "⚙ ▸ Tabs & folders: standing orders and Cargo bays (extra folders)")

- **Add folder…** picks a folder; **×** removes one. Each solution keeps its own list.
- Projects of your solution that sit outside the solution folder come aboard on their own, marked **project**. **Project folders outside the solution** switches that off for this solution; Claude then asks before it works in them, as anywhere else outside the solution.
- Changes apply to new tabs, and to an open tab when its Claude restarts. To bring a new folder into a conversation that's already going, take it to the **Engine room** and back: the conversation carries on.
- A folder that has gone shows **not found** and is left out until it's back; the tab says so when its Claude starts.
- Folders with **%** or **!** in their path can't be added, and neither can network paths (`\\server\share`): map the share to a drive letter and add that instead.

### Cortex link (VS tools for Claude)

With **⚙ ▸ Visual Studio ▸ Cortex link** on, Claude can look at Visual Studio itself instead of waiting for you to send it things:

- **The Error List**: the build and IntelliSense errors and warnings, so it can check its own changes compile.
- **Open documents**: which files you have open, which one is in front, and which have unsaved changes.
- **The selection**: what you've selected in the active document, so "fix this" works without pasting.
- **The diff viewer**: Claude can show you a change in VS's diff viewer before making it. Nothing is written; both sides are read-only copies.
- **The Output window**: the last lines of one of its panes (Build, Debug, Tests…), so you can ask "why did the build fail?" without pasting the log. Output can hold secrets (a connection string in a debug trace, say), so this one **asks first**, like any other permission prompt, unless your permission mode says otherwise.

These show up in the chat as tool calls like **get_diagnostics (visualstudio)**. Apart from the Output window, they don't ask permission. They work only inside this Visual Studio: the tools talk to the tab's own Claude process, with no network port.

- It's off until you switch it on. Switching it on reaches new tabs, and an open tab when its Claude restarts (take it to the **Engine room** and back to keep the conversation). Switching it off stops the tools at once.
- If Visual Studio is busy (a build, or a dialog waiting for you), a tool gives up after 20 seconds and tells Claude so.

### Claude in Chrome (your browser)

With **⚙ ▸ Visual Studio ▸ Long-range scope (Claude in Chrome)** on and Anthropic's Claude in Chrome extension in your Chrome, Claude can open your web app in Chrome, click through it, and read its console. Click **Scope @browser** under the message box (or type `@browser`) to make a message one for the browser; `/chrome` checks the connection. See [Settings](#settings) for the details.

![The Scope @browser chip](screenshots/browserchip.png "Scope @browser lit: this message is for Claude to do in Chrome")

### Ship's company (what Claude is told)

Every tab's Claude gets a few lines from Shiny Claude on top of its usual instructions. **⚙ ▸ Visual Studio ▸ Ship's briefing** and **⚙ ▸ Theme ▸ Ship's company** set them:

![Ship's company](screenshots/crew.png "⚙ ▸ Theme ▸ Ship's company: the crew persona")

- **Always**: only Claude's last message in a turn shows as a reply (what it writes between tool calls arrives as a short **Thinking** note), so Claude is told to put its answer in that last message.
- **Ship's briefing (VS host prompt)**: Claude knows it's working inside Visual Studio, that a file reference like `src/Orders/OrderService.cs:42` opens that line in the editor when you click it, and which solution is open. On to begin with.
- **Crew persona**: Claude goes by the tab's crew name (the one on the tab, like Kaylee Frye; the first tab, Serenity, is the ship herself) and calls you Capt'n. Now and then, and only in chat replies: never in code, comments, commit messages or documents. If your own CLAUDE.md says how Claude should address you, that comes first. On to begin with.
  - **Call me**: a name Claude goes by in every tab. Leave it empty for each tab's own crew name.
  - **Call you**: what Claude calls you. Leave it empty for no form of address.
  - Names can have letters, digits, spaces, apostrophes, hyphens and periods, up to 30 characters; anything else is refused with a note under the boxes.
- **Other sessions on this computer:** every Claude Code session on the computer can see the others (Claude Code's `ListAgents`) and send them messages, whichever Visual Studio or terminal they run in. So each tab's session name carries the open solution, like **Kaylee Frye (NetDoc)** (your tab still says Kaylee Frye), and with the Ship's briefing on, Claude is told that a session from another solution is someone else's work: it leaves it alone unless you bring it up, and if they do talk, it decides carefully and doesn't change files or run anything just because that session asked. Old jobs shows the tagged name as the conversation's title.
- Changes apply when a tab next starts or restarts: new tabs, **⋯ ▸ Fresh start**, or a trip to the **Engine room** and back (which keeps the conversation).

### Comms (MCP servers)

**⚙ ▸ MCP servers** lists the MCP servers the tab in front's Claude has, the same ones Claude Code's `/mcp` shows, without going to the terminal:

![Comms](screenshots/comms.png "⚙ ▸ MCP servers: the tab's MCP servers")

- Each server shows where it's set up (user, project, local, plugin…), how many tools it brings, and its state: **Signal clear (Connected)**, **Hailing (Connecting)**, **No signal (Failed)** with the reason, **Needs papers (Sign-in needed)** or **Silent running (Off)**.
- **Reconnect** tries a failed (or connected) server again, in place: the tab and its conversation stay as they are. Claude itself can't restart a server, so this is the place when one failed to start or dropped out. **On/Off** switches a server on or off. Off is kept for the folder, as `/mcp` does it, so the folder's other tabs drop the server when their Claude restarts.
- **Sign in…** opens `/mcp` in the **Engine room**, where the sign-in runs.
- **visualstudio** is the Cortex link's own server: switch it with **Cortex link** instead.
- **Refresh** asks again. A tab whose Claude isn't running shows the list from its last turn, with no buttons.
- **Add a server…** opens a form: a name; how Claude Code reaches it, either **a command it starts** (with its arguments, one per line, and any environment variables as `NAME=value`) or **a URL** (with any headers as `Name: value`); and where it's kept: **this project, for you**, **this project, for everyone** (in the project's `.mcp.json`, to commit) or **every project of yours**. It runs Claude Code's own `claude mcp add`.
- **Remove** (on a server you added that way) takes it out again, after asking.
- After adding or removing, a tab that isn't working has its Claude started again on the same conversation, so the change is live at once. A busy tab picks it up when its Claude next starts.

### Refits (Plugins)

**⚙ ▸ Plugins** shows the Claude Code plugins installed for you: skills, commands, hooks and MCP servers that come as one package.

- Each one has **On/Off** and **Uninstall** (which asks first).
- **Find a plugin** searches the plugin marketplaces you have (Anthropic's to begin with). Pick who it's for (**you**, every project; **this project, shared**; or **this project, just you**) and click **Install**.
- A plugin takes effect when a tab's Claude starts: open a new tab, or use **⋯ ▸ Reboot the ship**.
- It runs Claude Code's own `claude plugin` commands. A plugin that needs a question answered while it installs says so; install that one with `/plugin` in the **Engine room**.

![The Plugins page](screenshots/plugins.png "⚙ ▸ Plugins: installed plugins, and a marketplace search")

### Blend in (Follow Visual Studio)

Pick **Blend in (Follow Visual Studio)** under **⚙ ▸ Theme** and the chat takes Visual Studio's own colours: the background and text of its tool windows, its text boxes, and the theme's accent colour on **Send** and on your own messages. Change Visual Studio's theme (**Tools ▸ Theme**) and the chat changes with it straight away.

![Blend in, with Visual Studio's Light theme](screenshots/vstheme-light.png "⚙ ▸ Theme ▸ Blend in (Follow Visual Studio)")

- Code blocks stay on a dark panel, so code colours read the same in every theme.
- Warnings, errors and the tab lights keep the chat's own colours.
- Visual Studio 2026's colourful themes (Cool Slate, Juicy Plum and the rest) bring their accent colour along.

## Signing in again or switching accounts

Use **Extensions ▸ Shiny Claude ▸ Set Up AI...** (or **⚙ ▸ Account ▸ Set up AI**). There's a card for each AI, saying who is signed in and on which plan. Click **Reauthorize** beside the one you want to change.

![Set up AI](screenshots/signin.png "Set up AI: who is signed in to each, and Reauthorize to change accounts")

- **Claude:** pick the account type and click **Sign in**. A terminal opens under the cards and your browser asks you to approve; then every Claude tab uses the new sign-in.
- **Copilot:** the Copilot CLI's sign-in opens in a console window; follow it in your browser. When that window closes, the card shows who's signed in, and every Copilot tab uses it.

A tab that's still working finishes first, then goes over to the new sign-in.

**Use Claude** or **Use GitHub Copilot** at the bottom chooses what new tabs open on. **Not now** closes it and changes nothing there; a new sign-in stays.

## When something goes wrong

| What you see | What to do |
|---|---|
| **Dead in the water** | Claude stopped. Just send your next message; it starts again. |
| **Claude hasn't responded for 20 seconds** | It often comes back on its own, so you can wait. If it doesn't, use **⋯ ▸ Fresh start** or restart (below). |
| **Cortex is jammed** on the pill | Claude Code can't get through to Claude and keeps retrying by itself. Wait, or press **■ Full stop**. |
| **✗ Crash landing · turn failed** under a reply | The red error above it says why. Send your message again (or `/compact` first, if the conversation got too long). |
| **That message is too big to send** | Attach fewer or smaller pictures; the message goes back in the box. |
| **Not signed in / authentication errors** | **Extensions ▸ Shiny Claude ▸ Set Up AI...**, then **Sign in** or **Reauthorize** beside the AI the tab runs on. |
| **The chat is frozen or blank** | **Extensions ▸ Shiny Claude ▸ Restart**, or **Ctrl+\\, B** (works even when the chat itself won't respond). |
| **The chat keeps crashing** | The chat came back on its own three times in two minutes, so it's staying down. Click **Reboot the ship (Try again)** under the message, or use **Extensions ▸ Shiny Claude ▸ Restart**. |
| **Still working the problem…** when you close Visual Studio | A tab is still answering, or has background jobs. Closing stops them; **No** keeps Visual Studio open. |
| **A file link says it can't find the file** | The file may be outside the tab's folder; open it yourself or ask Claude for the full path. |

## Reporting a problem

The chat keeps a short diagnostics trace while it runs: what each tab's Claude process did, and any errors. Nothing has to be switched on first, and none of it goes to disk.

1. Click **⚙ ▸ About ▸ Mechanic's log ▸ Copy** soon after the problem, while the trace still covers it (it keeps the latest couple of thousand lines). The button says **Copied**.
2. Paste it into your bug report or message, with a line about what you did and what you expected.

The trace has no message text, but it does have folder paths, session ids and the tabs' settings, so read it over before you share it.

For a longer look, set the `SHINYCLAUDE_LOG` environment variable (any value) and restart Visual Studio: each Visual Studio window then also writes the trace to its own `%LocalAppData%\ShinyClaude\chat-session-<pid>.log`, and logs over a day old are cleaned up automatically. Developers can set `SHINYCLAUDE_RECORD` as well, which records everything that goes to and from Claude, conversation included, to turn into tests.

## Keyboard shortcuts

| Keys | What they do |
|---|---|
| **Enter** | Send the message |
| **Shift+Enter** | New line in the message |
| **Shift+Esc** | Stop Claude, wherever you are in the chat |
| **↑ / ↓** (empty box) | Earlier / later messages you sent |
| **/** | Slash commands |
| **@** | Mention a file |
| **Tab** | Fill in the highlighted command or file |
| **Ctrl+V** | Paste a screenshot as an attachment |
| **Ctrl+F** | Find in chat |
| **Enter / Shift+Enter** (in Find) | Next / previous match |
| **Enter / Esc** (in Old jobs' search) | Go to the first match / clear the search |
| **Esc** | Close a menu, list or the Find bar; leave btw mode, then close the btw answer |
| **Ctrl+Tab / Ctrl+Shift+Tab** | Next / previous tab (**Ctrl+PageDown / Ctrl+PageUp** too, if Visual Studio keeps Ctrl+Tab for itself) |
| **← / →**, **Home / End** (on a tab) | Go to another tab; **Delete** closes the tab (asking first while Claude works) |
| **↓ / ↑** (on a chip) | Open its menu. In a menu, **↑ ↓ Home End** move, **Enter** picks, **Esc** goes back to the chip |

**Tab** moves through the chat as on any page: the tabs, the buttons, the cards and the tool-card headers (**Enter** opens one). After you pick from a menu or answer a card, the keyboard goes back to the message box.

**Screen readers and Windows settings:** a reply is read out once, when it has landed, not while it streams; a card asking for your answer is read out at once, with the tab's name when it's from a tab in the background. With a Windows contrast theme on, the chat uses its colours; with **Animation effects** off, nothing pulses or flies.

### In Visual Studio

These work anywhere in Visual Studio. Press **Ctrl+\\**, then the letter (with **Ctrl** still held down or not):

| Keys | What they do |
|---|---|
| **Ctrl+\\, L** | Open the chat (**Extensions ▸ Shiny Claude ▸ Launch**) |
| **Ctrl+\\, F** | Add the file you're in, and the selected lines, to your message (**File location + selection**) |
| **Ctrl+\\, B** | Hard restart, for when the chat hangs (**Extensions ▸ Shiny Claude ▸ Restart**). If Claude is still working in a tab, it asks first. |

**Ctrl+\\** starts Visual Studio's own window keys too (**Ctrl+\\, E** opens the Error List). To change these, go to **Tools ▸ Options ▸ Environment ▸ Keyboard** and search for **ShinyClaude**.

## Just for fun

- **/shiny** plays a line from the crew; **/sound** plays a random clip from the show, any of them, even with sound effects off; **/vera** introduces Jayne's favourite gun.
- Leave the chat alone for ten minutes and the dinosaurs come to visit.
- Long replies get the walking dinosaurs; running agents get the Serenity convoy.
- Keep an eye on the background: every few minutes Serenity flies across behind the chat, from the left or the right, climbing or descending. Turn it off with **⚙ ▸ Theme ▸ Serenity flybys**. It stays away while Windows' animation effects are off or a contrast theme is on.
