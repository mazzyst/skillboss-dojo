# mr — reference: the ticket standard

Read by step 2, REWRITE, of the MR skill: [../SKILL.md](../SKILL.md).

## The ticket standard

The person reads the ticket first, as in a real team. The difficulty comes
from the technical reasoning, never from confusing writing or a hidden
fact.

1. **Short first.** A title, a description in two short paragraphs, three
   or four short criteria. The first paragraph (`requirement`) says the
   problem and its impact; the second (`context`) what one must know of
   the system. Do not repeat what the diff shows. A long ticket reads as
   an exercise, not as a ticket.
2. **The type shapes the description.** The title names its type: `Bug`,
   `Task`, `Improvement` or `Investigation`. A bug: what is observed, what
   is expected, the environment, how to reproduce it. An improvement: the
   limit today, its impact, the outcome wanted. A task: the motivation,
   the scope, the constraints. An investigation: the question, what is
   known, what to deliver; a supposed cause is never written as proven.
   "As a…, I want…" only for a real user need.
3. **A team comment when it carries something real.** Keep a lead's or a
   product owner's comment only when it brings a real constraint or
   decision: a capacity, a scope, a past incident. It never hints at the
   answer, and none is invented to look credible. Its author is a role,
   never a name.
4. **Testable criteria.** Each one is a behaviour someone can observe, or
   a measure with its conditions: where, under what load. At least one
   says what must stay true. Never "faster" or "robust" without a
   definition. The team's Definition of Done is not a criterion.
5. **Numbers with their scope.** A duration is an observation: where, over
   how many runs, from which event to which. Invented values stay
   plausible and agree with each other; from the person's real change, a
   value nobody knows is written as unknown. Never blame a delay on a
   cause without proof.
6. **Three layers, kept apart.** The ticket, then the proposal (the diff,
   the claim, the evidence, the pipeline), are shown before the verdict;
   the key and its notes only after the lock. Every fact the verdict needs
   is in the first two, and no parameter is left to guess: say an absence
   that matters, such as "no startup probe".
7. **The internal sheet, separate.** Before the key, write for yourself:
   the skill trained, the reasoning error aimed at, the expected verdict
   and the other defensible ones, the visible evidence for it, the lesson.
   A proposal may be right, wrong or short of proof: not every MR is
   faulty, and `MERGE` is a real answer. A ticket left incomplete on
   purpose exists only when the exercise is about asking for the
   requirement, and then the key rewards the question.
8. **Validate before publishing.** Before you show the case, ask: could a
   real team use this ticket? Are the need and its impact clear? Do the
   criteria judge the proposal? Is every deciding fact visible? Does the
   ticket keep the answer out? Does the key link the change, the behaviour
   and the consequence? Is another verdict defensible from the same facts?
   If one is, make the case clearer, or say so in `whyOthersWeaker`.
9. **The essentials, in the team's voice.** Every ticket carries a goal, a
   scope, observable criteria and the technical conventions a clear
   decision needs, and states every constraint that is mandatory. No extra
   headings: the goal and the scope go in the description, the
   conventions and constraints in the team comment, the way a real lead
   reminds them. The answer and the trap's explanation stay in the key.
