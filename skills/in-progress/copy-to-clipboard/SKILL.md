---
name: copy-to-clipboard
description: "Reformat text for its destination and put it on the clipboard"
argument-hint: "[default: slack] slack | email | plaintext"
disable-model-invocation: true
---

## Use this when

- a part of conversation needs to get delivered to other counterparts
- "copy that to clipboard plz", which is how this usually arrives. The draft
  is almost always already in the previous turn, so this reformats and stages
  it rather than writing something new.

## Do not use this when

a target channel/medium and message type has a fixed template

The template owns the message, and usually a skill owns the template. A data
incident going to #datascience is the live example: it has a fixed opening,
its updates belong in the original thread rather than as a new post, and
`communicate-incident` already carries both. Call the Skill tool with that
instead of reformatting by hand.

## Principles

- Call the Skill tool with "writing-style" to choose words and build sentences.
- Reformatting changes the shape, never the meaning.
- The reader starts with none of this conversation. Every term, ID and name
  they cannot resolve on their own is either explained in line or cut.
- Being tagged is stressful. Tag only the person who has to act.
- Find where the text is going and read what was said there already. The
  thread sets the register, the vocabulary and what counts as old news.
- Ask first, reason second, and keep the reason brief. Close with the
  question you want answered. A draft that opens with background and buries
  the ask comes back as "that's too long".
- The destination's own format wins over any personal default. Where a house
  template exists, follow it exactly, including the parts you would not write
  yourself. The incident playbook opens with a warning emoji; that is the
  playbook's call, not yours to tidy away.

## Rules

1. Link every reference, not only the important one: PR numbers, ticket IDs,
   Slack threads, run URLs. Check each target matches its label and opens
   **for the audience**. A link only you can open advertises context and then
   withholds it, which is worse than no link. Cite the shared doc or the
   stable ID, never a private plan or a pointer to this session.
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

**Paste Markdown.** Slack's composer converts `**bold**`, `[label](url)` and
nested bullets as they land. That is the format to produce: a draft written
in `<url|label>` came back as "can you use just markdown format? the link
message format is broken."

`<url|label>` is correct only for a message sent **through the API**, where
no composer runs to do the conversion. This skill stages text for a human to
paste, so it is the wrong format here.

Two things Slack lacks whatever you paste:

| Markdown | in Slack |
| --- | --- |
| `# Heading` | no headings, use a bold line |
| a table | no tables, one line per row |

**Write characters, not entities.** `&gt;`, `&lt;` and `&amp;` paste
literally rather than as `>`, `<` and `&`. A blockquote is `>`.

**A pasted @mention notifies nobody.** It arrives as plain text, so resolving
the handle first buys nothing. Leave the name as written, and list every
mention Humphrey has to retype and pick from Slack's autocomplete.

**Keep link labels plain.** Inline code inside a label splits the link, and
only the part before the code stays clickable. Leave a blank line between the
last bullet and a closing paragraph, or they run together.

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
there. Notes to Humphrey go in the conversation, never on the clipboard.

Strip the display markup the draft was shown with. A draft quoted back at
him as `> ...` must reach the clipboard unquoted, or it pastes into GitHub as
a blockquote.

End with a short **Before you post** list, because every draft he has
accepted ended with one:

- placeholders still to fill
- any claim you could not verify, named as such
- mentions he has to retype
- decisions left to him
- anything Rule 2 cut
- what the clipboard held before you overwrote it, when it held something
