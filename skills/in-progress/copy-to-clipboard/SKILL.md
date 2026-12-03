---
name: copy-to-clipboard
description: "Reformat text for its destination and put it on the clipboard"
argument-hint: "[default: slack] slack | email | plaintext"
disable-model-invocation: true
---

## Use this when

- a part of conversation needs to get delivered to other counterparts
- user asked to copy to clipboard

Not for a data incident going to #datascience. That has a fixed template, a
thread discipline and a skill of its own: call the Skill tool with
"communicate-incident" instead.

## Principles

- Call the Skill tool with "writing-style" to choose words and build sentences.
- Reformatting changes the shape, never the meaning.
- The reader starts with none of this conversation. Every term, ID and name
  they cannot resolve on their own is either explained in line or cut.
- Being tagged is stressful. Tag only the person who has to act.
- Find where the text is going and read what was said there already. The
  thread sets the register, the vocabulary and what counts as old news.
- The destination's own format wins over any personal default. Where a house
  template exists, follow it exactly, including the parts you would not write
  yourself. The incident playbook opens with a warning emoji; that is the
  playbook's call, not yours to tidy away.

## Rules

1. Include a backlink to a key reference, and check it resolves **for the
   audience**. A link only you can open advertises context and then withholds
   it, which is worse than no link. Cite the shared doc or the stable ID,
   never a private plan or a pointer to this session.
2. Carry nothing the audience is not cleared for: credentials, customer
   names, PII, anything from a private channel or an unannounced incident.
   This is the one rule with no judgement call in it. When in doubt, cut it
   and say what was cut.
3. Do not post it yourself. Hand it over and let Humphrey send it.
4. Track where it's posted.
5. Keep a ledger at `~/.claude/logs/copy-to-clipboard.md`, creating the
   directory on first use. One line per hand-off: date, destination,
   one-line subject, backlink. Markdown, not JSON.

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

The subject line is the whole message for most readers. Make it the finding,
not the topic: "Sweeps need a re-run for Nov 28-30" rather than "Sweeps
update".

Put the ask in the first two lines. That is roughly what a phone preview
shows, and a reader who stops there should still know what you want from
them.

No Markdown. Mail clients render plain text or HTML, so `**bold**` and
`[label](url)` arrive literally. Write the URL out in full, and separate
points with blank lines rather than `#` headings.

Say why each recipient is there. Someone who has to act goes on To and is
named in the ask; someone who only has to know goes on CC. A reader who
cannot tell which one they are will assume the other.

## Plaintext

The fallback for a commit message, a ticket field, a terminal paste, a review
comment. No markup survives, so nothing may depend on it: no bold, no label
links, no tables. URLs go in bare. Wrap at 72 columns, because the
destination usually will not.

## Hand-off

Pipe the finished text through `pbcopy`, then show it in the conversation so
Humphrey can read what he is about to paste.

The clipboard carries the message body and its backlink, nothing else: no
preamble, no "here you go", no code fence. What is on the clipboard is what
goes in the composer, so anything you would not want pasted does not belong
there. Notes to Humphrey (handles that need fixing, what was cut under Rule
2, where it is going) go in the conversation, never on the clipboard.
