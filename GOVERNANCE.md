# FOG Project governance

This document describes how the FOG Project works today. It applies to each
repository in the FOGProject organization that has no `GOVERNANCE.md` of its own.

## Roles

- **Lead maintainer:** Tom Elliott ([@mastacontrola](https://github.com/mastacontrola)).
  The lead maintainer makes the final decisions on direction, merges, and releases.
- **Maintainers:** [@darksidemilk](https://github.com/darksidemilk),
  [@rluzuriaga](https://github.com/rluzuriaga).

## How decisions are made

The lead maintainer makes the decisions. Discussion happens in GitHub issues, in
pull requests, and on the [FOG forums](https://forums.fogproject.org).

## How changes land in FOGProject/fogproject

- Changes arrive as pull requests to `dev-branch`.
- The branch rules on `dev-branch` require a pull request, the required status
  checks, and the merge queue. Merges use merge commits only.
- A release is made from `dev-branch`. The release commit merges to
  `dev-branch`, `stable` moves to that commit, and the release gets a tag.

## Security reports

Do not report a vulnerability in a public issue. Report it privately through
GitHub private vulnerability reporting:
<https://github.com/FOGProject/fogproject/security/advisories/new>

## If the lead maintainer becomes unavailable

Nothing else is written down. The organization's owners hold admin rights to
every repository and can appoint a new lead maintainer.

## Changes to this document

The lead maintainer can update this document at any time.
