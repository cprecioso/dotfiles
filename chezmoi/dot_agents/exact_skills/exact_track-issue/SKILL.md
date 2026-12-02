---
name: track-issue
description: Record deferred work as a GitHub issue with a terse body, detailed findings attached as issue artifacts, and parent/sub-issue, blocked-by/blocking and related links. Use when the user says "track this", "file an issue for later", "document this as an issue", or invokes /track-issue.
---

# Track issue

Turn work we are not doing now into a GitHub issue someone can pick up later without redoing the investigation.

## 1. Body: terse, human, skimmable

- First paragraph: what to do and why it matters, in one or two sentences.
- If blocked or deferred, one sentence on why.
- Point to the artifact ("Findings are in the artifact.") and any draft PR/branch.
- Below that, optionally, a short section only for things that would otherwise have to be rediscovered or that don't follow logically: non-obvious gotchas, dead ends, exact repro commands. Never restate the title, the artifact, or what the reader can infer.
- Must not read as AI-written: no headers for a 3-line body, no "Overview/Summary/Next steps" boilerplate, no bold-everything, no hedging, no em dashes. Write like an engineer's note to a teammate.

Title: imperative, specific, short.

Before creating, check the repo's labels (`gh label list`) and issue templates, and search for duplicates (`gh search issues --repo OWNER/REPO "<terms>"`).

## 2. Artifacts: the detailed part

Put in-depth analysis, measurements, accounts of previous attempts, design notes, or other detailed reports in issue artifacts, not the body. Still concise, but complete enough that whoever picks it up doesn't repeat the work. Write them to a temp file first.

`gh issue artifact` (preview, gh >= 2.106):

```sh
# Create a markdown document; '#Name' sets the artifact name (no parentheses)
gh issue artifact create <issue> -R OWNER/REPO 'findings.md#tsc --build findings on TS 6'
# Several at once, or from stdin / inline
gh issue artifact create <issue> a.md 'b.md#Nice name' https://example.com/link
gh issue artifact create <issue> --body-file - --name 'Name' < notes.md
# .html becomes an embedded HTML doc; --type {generic|plan|embedded_html}; --attach 'img.png#alt'
gh issue artifact list <issue> -R OWNER/REPO [--json ...]
gh issue artifact view|edit|download|delete ...
gh issue artifact edit <issue> <artifact-number> --body-file new.md
```

## 3. Relationships

Set every relationship that applies: parent/sub-issue, blocked by/blocking, related. Look up candidate issues first (`gh search issues`, `gh issue view N --json title,state`), and confirm with the user if the target is ambiguous.

On create:

```sh
gh issue create -R OWNER/REPO --title "..." --body-file body.md \
  --parent 1840 --blocked-by 5514 [--blocking N] [--label ...]
```

On an existing issue:

```sh
gh issue edit N -R OWNER/REPO --parent P --add-blocked-by B --add-blocking X --add-sub-issue S
# also --remove-parent, --remove-blocked-by, --remove-blocking, --remove-sub-issue
```

"Related" has no gh flag yet; use GraphQL with node IDs:

```sh
gh api graphql -f query='query{repository(owner:"OWNER",name:"REPO"){a:issue(number:N){id} b:issue(number:M){id}}}'
gh api graphql -f query='mutation{addRelatesTo(input:{issueId:"<idA>",relatedIssueId:"<idB>"}){clientMutationId}}'
# removeRelatesTo takes the same input. GraphQL also has addSubIssue(issueId,subIssueId), addBlockedBy.
```

Verify at the end:

```sh
gh api graphql -f query='query{repository(owner:"OWNER",name:"REPO"){issue(number:N){url parent{number} blockedBy(first:10){nodes{number}} blocking(first:10){nodes{number}} relatesTo(first:10){nodes{number}} subIssues(first:10){nodes{number}}}}}'
gh issue artifact list N -R OWNER/REPO
```

Report back the issue URL and the relationships set, in one or two lines.
