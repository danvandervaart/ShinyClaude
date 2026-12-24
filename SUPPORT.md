# Getting help with ShinyClaude

## First, check the guide

Most questions are answered in the [User Guide](https://danvandervaart.github.io/ShinyClaude/),
especially these sections:

- [When something goes wrong](docs/UserGuide.md#when-something-goes-wrong): what each warning means and what to do.
- [Signing in again or switching accounts](docs/UserGuide.md#signing-in-again-or-switching-accounts)
- [Keyboard shortcuts](docs/UserGuide.md#keyboard-shortcuts)

## Quick fixes

| Problem | Try |
|---|---|
| The chat is frozen or blank | **Extensions ▸ Shiny Claude ▸ Restart**, or **Ctrl+\\** then **B** |
| Not signed in, or authentication errors | **Extensions ▸ Shiny Claude ▸ Set Up AI...**, then **Sign in** or **Reauthorize** |
| Claude stopped mid-task (*Dead in the water*) | Send your next message; it starts again |
| The conversation got too long | Type `/compact`, then send your message again |

## Still stuck?

[Open a bug report](../../issues/new?template=bug_report.yml) and include the
**Mechanic's log**:

1. Soon after the problem, click **⚙ ▸ About ▸ Mechanic's log ▸ Copy**.
2. Paste it into the report with what you did and what you expected.

The log has no message text, but it does have folder paths, session ids and tab
settings. **Read it over before you post it**, because issues here are public.

For a longer look, set the `SHINYCLAUDE_LOG` environment variable (any value) and
restart Visual Studio. Each Visual Studio window then also writes the trace to
`%LocalAppData%\ShinyClaude\chat-session-<pid>.log`.

## Ideas and requests

[Request a feature](../../issues/new?template=feature_request.yml). Say what you're
trying to get done, not only the feature you picture. It helps find the best fix.

## Problems with Claude Code itself

If the same problem happens when you run `claude` in a plain terminal, it belongs to
the Claude Code CLI: <https://github.com/anthropics/claude-code/issues>.
