# Security policy

## Reporting a vulnerability

Please **don't** report security problems in a public issue.

Use GitHub's private reporting instead: go to the
[Security tab](../../security/advisories/new) and choose **Report a vulnerability**.
Only the maintainer can see the report.

Please include:

- the ShinyClaude version (**⚙ ▸ About**) and your Visual Studio version,
- what an attacker could do, and what they'd need first,
- the steps to reproduce it.

You'll get an acknowledgement within a few days. Once a fix ships, the advisory is
published with credit to you, unless you'd rather stay anonymous.

## Supported versions

Only the latest release gets security fixes. Visual Studio updates Marketplace
installs automatically unless that's switched off. If you installed the VSIX from
this repository, download the [latest release](../../releases/latest) before reporting.

## Scope

ShinyClaude hosts the Claude Code CLI inside Visual Studio. Problems in the CLI
itself, or in Claude's behaviour, belong with Anthropic:
<https://github.com/anthropics/claude-code/security>.
