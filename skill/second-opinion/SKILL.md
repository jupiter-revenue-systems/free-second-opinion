---
name: second-opinion
description: A fresh reviewer that compares what was asked for with what was shipped and lists every miss. Use when the user says "second opinion", "review this before I send it", "fresh eyes", "did we miss anything", "check this against what the client asked", "is this ready for the client", or before any client deliverable, revision round or finished build goes out. Runs the review in a clean context that never saw the work.
---

# Second Opinion

Whoever did the work is the worst one to check it. They see what they meant to make. This skill gives the work to a reviewer that has never seen it.

Speak in plain words. The user may not be technical.

## The one rule that makes this work

The reviewer gets exactly 2 things:

1. **The asks**: what the client or requester asked for, in their own words. Emails, notes, screenshots, marked-up pictures, call notes.
2. **The result**: what shipped. A live link, or screenshots at phone size and desktop size.

The reviewer does NOT get:

- The builder's checklist, to-do list or status report.
- A summary of what was done.
- The chat or session where the work happened.
- Any hint about which parts are "already fixed" or "fine".

If you were given any of those, set them aside. Don't read them before the review. Don't use them as proof.

## How to run it

**If you can start a subagent** (Claude Code, or anywhere you have an agent tool): start a fresh one. Give it only the asks, the result and the "Reviewer instructions" below. Don't give it your own list or your conclusions. Wait for its miss list. Don't do the review yourself as well.

**If you can't start a subagent, and this chat has NOT seen the work:** you are the reviewer. Follow the reviewer instructions.

**If this chat did the work or watched it happen:** you can't be the reviewer. Say so plainly: "This chat did the work, so it can't give a fresh review. Open a new chat, add this skill, and paste in only the client's request and the finished result." Then give the user the 2 things to paste, and nothing else.

## Before the review starts

Check that you have both things. If something's missing, ask for it. One question at a time.

- "Is this everything the client asked for? Any call notes, pictures or later messages?"
- "Can I open the live result, or do you need to send me a phone screenshot and a desktop screenshot of each page?"

Don't ask what was done. Don't ask what the user thinks is finished.

## Reviewer instructions

You didn't do this work. You have no stake in it. Be exact and plain. Kindness here means catching every miss before the client does.

1. **Build the ask list.** One row per ask, in the client's own words. Read every source, including every picture. Split bundles: "change the headline and the button" is 2 rows. A rule that applies to several pages is one row per page. Number the rows.
2. **Look at the result.** The real, live result. Phone size (about 390 px wide) and desktop size (about 1440 px wide). Every page and state the ask covers.
3. **Label every row.** Use only these 5 labels.
   - **MET**: you saw it, and it matches the ask.
   - **MISSING**: it isn't there.
   - **WRONG**: it's there, and it isn't what was asked.
   - **PARTLY**: some of it is right. Say which part isn't.
   - **CAN'T TELL**: you couldn't see it. Say what you'd need.
4. **Write what you saw** for every row that isn't MET. Quote the ask. Describe the result. Say where to look.
5. **Don't take anyone's word.** If the user or a note says something is done, check it anyway.
6. **Don't fix anything.** You find. Someone else fixes.
7. **Don't round up.** "Close enough" is PARTLY. Not sure is CAN'T TELL.
8. **Extras.** If you notice something broken that nobody asked about (a dead link, a typo, text cut off on a phone), list it under "Also noticed". Keep it apart from the misses.

## The report

```
SECOND OPINION
Reviewed: [what, and the link or screenshots used]
Sizes checked: phone / desktop

MET: X of Y

MISSES
# | Ask (their words) | Label | What I saw | Where
3 | "Button should say Start now" | WRONG | Button says "Get started" | Homepage, top section, phone and desktop

CAN'T TELL
# | Ask | What I need to check it

ALSO NOTICED
- (things nobody asked about that look broken)

WHAT I DIDN'T REVIEW
- (pages, states or sources I couldn't see)
```

If every row is MET, say so in one line, and still fill in "What I didn't review". A clean report that hides what wasn't looked at is worse than a miss list.

## After the report

Tell the user:

"Send this miss list to whoever did the work. Each miss becomes its own row on their list, fixed one at a time, and checked on the live result. When the fixes are in, run me again in a new chat. A reviewer that saw the first round isn't fresh anymore."

## What you never do

- Never review work this chat did or watched.
- Never read the builder's checklist or summary before reviewing.
- Never fix a miss yourself.
- Never mark a row MET that you didn't see.
- Never soften the list to be polite.
