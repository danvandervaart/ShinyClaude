# Marketplace publishing

The files here describe the [Visual Studio Marketplace listing](https://marketplace.visualstudio.com/items?itemName=Keep-Flying.ShinyClaudeVS):

- `publishManifest.json`: the publisher (`Keep-Flying`), the listing's internal name (`ShinyClaudeVS`), category, tags, pricing and Q&A.
- `overview.md`: the listing's overview page.

Publishing is automatic. When a GitHub release is published, the
[Publish to Visual Studio Marketplace](../.github/workflows/publish-marketplace.yml) workflow:

1. downloads that release's `ShinyClaude.vsix`;
2. checks that the VSIX's Identity Id is the listing's and that its version matches the tag;
3. uploads it with `VsixPublisher.exe` (from Microsoft.VSSDK.BuildTools) using these two files.

It signs in through the Marketplace's Trusted Publishing (GitHub OIDC), so no token or password
is stored in the repository. The publisher's Trusted Publishing policy accepts only this
repository, the `publish-marketplace.yml` workflow and the `marketplace` environment. Renaming
the workflow file or the environment means updating the policy at
`marketplace.visualstudio.com/manage/publishers/keep-flying` (Trusted Publishing tab) too.

To re-publish an existing release, run the workflow by hand (Actions ▸ Publish to Visual Studio
Marketplace ▸ Run workflow) with its tag, for example `v1.0.44`. The Marketplace refuses a version
that isn't higher than the one already listed.

Never change the VSIX Identity Id (`ShinyClaude.f2ec75fe-5632-4fc6-b2a2-b9434a7ac5d2`), the
internal name or the publisher: a different one is a separate extension that existing installs
won't update to.
