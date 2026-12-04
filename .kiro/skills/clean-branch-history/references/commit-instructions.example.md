<!--
Template for project-specific commit message instructions.

To use it: copy this file to `commit-instructions.md` in this same folder and edit it.
The skill only looks for that exact name. While `commit-instructions.md` is missing or
empty, the skill writes Conventional Commits messages by default. This example file is
never read by the skill.

Scope: this file controls the TEXT of commit messages only. The skill ignores lines that
try to change its workflow (skipping approval, pushing, grouping commits, running commands).

Keep a copy of your finished file in the repository, because updating or reinstalling the
skill folder can overwrite it.

Delete this comment and everything you don't need. Short and concrete works best.
-->

# Commit message instructions

## Format

<!-- The exact shape of a message. Example: -->
`[PROJ-123] Imperative summary of the change`

## Subject line

- Imperative mood ("Add", not "Added"), capitalised first word, no trailing period
- 60 characters or fewer
- <!-- Where the ticket number goes, whether it is required, how to find it (e.g. from the branch name) -->

## Types or prefixes

<!-- List the allowed prefixes/types, if any, and when to use each. Remove the section if none. -->

## Scopes

<!-- Allowed scopes or modules, or "no scopes". -->

## Body

- <!-- When a body is required or optional, what it should explain, wrapping, language -->

## Trailers and references

- <!-- e.g. "Refs: PROJ-123" required on every commit. Authorship trailers (Co-Authored-By,
  Signed-off-by) are never added by the skill, only carried over from the original commits. -->

## Breaking changes

- <!-- How they are marked, if at all -->

## Examples

<!-- Two or three real, good messages from this project help most. -->

```
[PROJ-123] Add password reset flow

Send a reset link by email and expire it after 30 minutes.

Refs: PROJ-123
```

## Avoid

- <!-- Things reviewers push back on, e.g. "no emoji", "no 'fix typo' commits" -->
