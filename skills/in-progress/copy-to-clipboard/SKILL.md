---
name: copy-to-clipboard
description: "Rephrase or reformat text into an optimized format for target medium"
argument-hint: "[default: slack] slack | email | plaintext"
disable-model-invocation: true
---

## Use this when

- a part of conversation needs to get delivered to other counterparts
- user asked to copy to clipboard

## Principles

- Follow ASD-STE100's guide to choose words and write sentences.
- Do not alter original meaning when we reformat.
- Being tagged is stressful. Tag only person who is needed.
- Aware of context of conversation as much as we need.

## Rules

1. Include a valid backlink to a key reference.
2. Do not post yourself. Let user post it.
3. Track where it's posted.
4. Keep a ledger at <proper-location-for-skill>/.logs/<universal-session-id>/log.json. Doesn't need to be a json tho.

## Slack

Slack renders mrkdwn, not Markdown. The conversions:

| Markdown | mrkdwn |
| --- | --- |
| `**bold**` | `*bold*` |
| `*italic*` or `_italic_` | `_italic_` |
| `[label](url)` | `<url\|label>` |
| `# Heading` | a bold line, there are no headings |
| `- item` | `•` item, indent nested levels with spaces |
| a table | one line per row, there are no tables |

**Write the characters, not their entities.** The text goes on the clipboard
for a human to paste into the composer, where `&gt;`, `&lt;` and `&amp;`
render as themselves rather than as `>`, `<` and `&`. A blockquote is `>`.
(Posting through the API escapes them; pasting does not, and this skill
pastes.)

**Resolve every handle, never guess one.** A wrong `@name` pings a stranger,
which costs more than leaving the tag out. Look each one up with
`slack_search_users`. Where the person is not found, leave `@?name` in the
text and say which ones need fixing, so the gap is visible before it is
posted.

## Email

## What else?
