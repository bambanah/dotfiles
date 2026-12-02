---
name: pr
description: Use when the user asks you to create or update a PR.
---

# PR

## 1. Read the template

Find this repo's PR template - `.github/PULL_REQUEST_TEMPLATE.md`, `.github/PULL_REQUEST_TEMPLATE/`, `docs/`, or the repo root - and read it. Several templates: ask which. No template: the body is a `## Description` heading over the change bullets.

## 2. Read the change

Read the branch's commit titles and diff it against its merge-base with the base branch. Harvest ticket IDs from the branch name and commit titles.

## 3. Write the body to a scratch file

Reproduce the template **verbatim**: every heading in its original order, wording, and level; every checkbox item with its original text. Drop the HTML comments - they are instructions to you, and you have followed them.

End the body on its own content, with no "Generated with Claude Code" footer.

Write the description as a **release note**: what changed, in words a product manager would follow, with the diff left to carry the how.

- Usually one to three bullets, one line each, each naming an outcome: what a user, or a developer working in the repo, can now do or will notice. "Add UI to create/edit value mappings on a pipeline"; "Bump GC and ANZTCT superset to `tenancy-v6.10.3`"
- Name things by their product name, the way the ticket does; code identifiers, files, libraries and mechanisms stay in the diff
- A why earns one plain-sentence bullet only when a reviewer would otherwise block on it: a non-obvious constraint, manual testing
- Tick each checkbox from evidence in the diff (touched endpoints, envars, tests). An item you cannot settle from the diff goes to the user.
- A section the diff and conversation cannot fill - screenshots, ticket links - keeps its heading and carries a bare `-`, and you name it when you report

## 4. Open it

Show the user the title and body and ask for approval to push. Once they approve, push the branch, then `gh pr create --base <base> --title <title> --body-file <scratch file>`. Title follows the convention of the branch's commit titles. Report the URL, plus every section left bare and every checkbox the user must settle.
