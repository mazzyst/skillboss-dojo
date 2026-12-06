---
name: skillboss-mr
description: Use when the person wants to practise reviewing a merge request on their own work, an agent's or a teammate's, without sending anything anywhere. Answers to plain words such as "make me an MR to review", "turn this change into a review" or "forge an MR from my history". Builds one play link on this machine after the person says "play it", and writes one MR file after they say "forge it". Free, offline, no telemetry.
---

# mr — a change from your own project becomes a review you play

Version 0.4.0 · from the SkillBoss Dojo · Apache-2.0 · see [../NOTICE](../NOTICE)

An MR here is one change, a few lines of diff, rewritten from the person's
own project. The person reviews it in three shots: the line that decides,
the verdict, the reason they would write on it. There are three verdicts:
fix it (CHANGES), ask for evidence (PROVE IT), accept it in scope (MERGE).
The answer opens only after the review is locked.

The case reads like a real team's MR: a ticket with its acceptance
criteria, the author's claim cut into its promises, the pipeline, and a
debrief the person reads after the lock. This skill is the contract for
that standard. The forge checks every rule that is a shape; the editor
reads every rule that is a fact.

The change stays on this machine. The play link carries the case after its
`#`, a part of an address the browser never sends to any server, and the
page it opens forbids every connection. Nothing is sent, in this skill or
in that page.

## Your row of the table

The format's table ([../SPEC.md](../SPEC.md), "Which moment becomes which
kind") gives this skill one row: *A change the person or their agent made,
where the review decides.* That is an MR.

If what the person points at is *The agent gave a confident answer, and it
was wrong*, that is a boss: the boss skill writes it
([../boss/SKILL.md](../boss/SKILL.md)). If it is *Something went wrong in
the person's own app, or almost did*, that is a story: the debrief skill
writes it ([../debrief/SKILL.md](../debrief/SKILL.md)). If it is *a move
made well*, that is a kata ([../kata/SKILL.md](../kata/SKILL.md)). Say so
in one line and stop. Never write a weak MR from another moment.

## How to speak to the person

- One short sentence per question. One idea per sentence.
- Everyday words, in the person's own language.
- A house word gets a plain explanation the first time it appears.
  An **MR** is a merge request: a change someone asks to merge.
  The **key** is the answer: the line, the verdict and the reason.
  The **play link** is the address that opens the review in a browser.
- No praise, ever. Say what the change does, not how well it was reviewed.

## What the agent does

1. **FIND.** Walk down the ladder below and stop at the first rung that
   gives one change. Ask before you read anything on a rung.
2. **REWRITE.** Turn the change into a case at the ticket standard
   ([references/ticket-standard.md](references/ticket-standard.md)):
   the ticket (its title, its description, its criteria, a team comment
   when it carries something real), then 4 to 30 diff lines, the author's
   claim and its promises, the evidence and the pipeline, the scope.
   Rewrite every name before you show anything: the company, the product,
   people, hostnames, internal addresses, ticket numbers. Keep the shape
   of the mistake, never a value.
3. **DRAFT.** Write three reasons for each verdict, nine in all, and the
   key, by the method ([references/key-method.md](references/key-method.md)):
   the verdict, the decisive lines and
   condition, the smallest check, a check of each criterion and of each
   promise, the trap, a note on each decisive line, the fix, what the
   proof showed, what the ticket asked, the lesson's name. The key's
   reason is never the longest of the nine.
4. **TWIN.** When the case allows it, write its twin: the same case with one
   to four diff lines turned, so that another verdict is right. Most often it
   is the change done properly, where `MERGE` is the answer. When the case
   comes from a fix, the twin is not invented: the change as it was is the
   MR, and the same lines after the fix are the twin. Rewrite both sides
   with the same names, so that the same lines turn. If, during the work,
   you saw the same check fail on the change and pass on its fix, write the
   two words in `twin.check`. Run none of the project's code for the
   forge, its tests included. The twin shares the ticket, the claim
   and the nine reasons; it brings only its own diff and a short key. If no
   honest twin exists, write none: a forced twin teaches nothing.
5. **GUARD.** Run the guard
   ([references/fields-and-guard.md](references/fields-and-guard.md)) on
   every field, before showing anything.
   Each refusal is a field path, never a value.
6. **SHOW.** Show the case without the key: the ticket, the diff, the
   claim and its promises, the pipeline, the nine reasons. Ask one thing: is anything in it still private?
7. **PLAY.** After "play it", build the play link on this machine with the
   recipe below, and give it as the last line. Never open a browser; never
   call the network. Never pick a line, a verdict or a reason for the
   person, and never say the key before they lock their review. The play
   link never carries the twin.
8. **DOOR.** After "forge it", write the MR file to
   `.skillboss/mr-<theme>-<YYYY-MM-DD>.json` and print the same JSON below
   it. Say where it is saved. It stays in the person's project. The person
   signs the MR themselves on SkillBoss: their line, their verdict, their
   reason. Never sign for them, and never tell them the key before they
   have signed.

## The ladder

Rung 1 reads nothing new. From rung 2 on, each rung reads less of the
person's work than the one above it. The person can stop on any rung, or
skip it.

1. **This conversation.** A fix you made with the person just now: the
   change as it was, the fix, and any check you saw fail then pass. You
   already hold all of it. Nothing more is read.
2. **The local history.** A merged change that a later commit fixed or
   reverted. The pair gives the key: the change as it was merged is the MR,
   its fix is the twin, and the decisive line is among the lines that
   differ between them. Read both sides with `git show`, on this machine:
   the file as it was merged, and as the fix left it. Prefer a change the person did not review themselves,
   and a fix that turns one to four lines of one file.
3. **The tools already connected to you.** A merge request the person can
   already read through a code host tool they connected themselves. Read
   it where it is. Nothing new is connected.
4. **The work in progress.** The person's own change before they send it,
   from `git diff`. There is no key: the author is `DEVELOPER`, and the
   page shows their review only.
5. **The stack of the repository.** No change to read. Write a case from
   the files the repository uses (a workflow, a manifest, a Terraform
   file) and one of the agent mistakes below.
6. **The MR of the day.** Nothing in the project fits. Give the address
   `https://skillboss.dev/app/review` and stop.

Agent mistakes that make a good case, by theme:

- `agile`: the change meets the ticket's words and misses its intent.
- `git`: a force push, a rebase or a hook that rewrites someone's work.
- `k8s`: a probe, a limit or a selector that looks right and never fires.
- `cloud`: a policy or a lifecycle rule one level wider than asked.
- `ci-cd`: a cache key, a trigger or a permission that skips a check.
- `sre`: an alert that never fires, or fires on the wrong window.
- `security`: an input trusted one hop too far.

## The play link, built on this machine

The link is the page's address, then `#v1.`, then the case's `body` as
compact JSON in base64url (no padding). Build it with one local command,
from the drafted file:

```sh
node -e "const b=JSON.parse(require('fs').readFileSync(0,'utf8')).body;delete b.twin;process.stdout.write('https://skillboss.dev/play/mr.html#v1.'+Buffer.from(JSON.stringify(b)).toString('base64url'))" < case.json
```

Opening the link loads one page and sends nothing else: the browser keeps
the part after `#` to itself. The page is one file, so the person can also
save it and open the saved copy. Its sha256 is listed under `pages` at
`/api/v1/protocol/guards`, for the person to compare if they want to.

The page shows the ticket, the promises and the pipeline before the
review, and the checks and the notes only after it is locked.

For work in progress (rung 4), leave `key` out of the link's body: the page
shows the person's own review and no key.

## What the human does

- Read the case before it becomes a link.
- Remove anything still private.
- Say "play it", then play the review.
- Say "forge it" only if they want the file kept.

## What never happens here

- No file is written but the one MR file, and only after "forge it".
- No value is printed: a location, never a key, a token or a secret.
- No name of a person, a colleague, a client or a company enters the case.
- The agent never reviews for the person, and never says the key before
  the review is locked.
- No network call, no telemetry, no background service. The case is never
  sent: the play link is built here and opened by the person.
- No claim word, in any field: the list is the boss skill's, in
  [../boss/SKILL.md](../boss/SKILL.md). A review says what a change does;
  it never says an app is safe.
- No code of the project is run for a forge, and nothing is downloaded to
  run on this machine. `twin.check` reports what was seen during the work.

## What this skill is not

Not a test of your app, not a statement about your app, not a score of
you. A review you play here never approves a merge at your company. The
format is in [../SPEC.md](../SPEC.md).
