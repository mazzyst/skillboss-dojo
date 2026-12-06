# mr — reference: the method for the key

Read by step 3, DRAFT, of the MR skill: [../SKILL.md](../SKILL.md).

## The method for the key

A case teaches only if its key is true. The forge checks shapes; it cannot
check a fact. So the key follows this method.

- **The documentation you know.** Check every decisive claim against the
  official documentation of the version the change uses, as you know it.
  Cite the official documentation and its version in `source`, for
  example "npm v10, npm-ci". Never invent a version, a commit or a hash.
  You read no page on the network for this: the editor reads the
  documentation before a case goes any further.
- **Three kinds of statement.** Keep apart what the documentation says,
  what the case assumes, what was measured. Every assumption that decides
  the verdict is written in the ticket, the `context` or the `evidence`.
  A duration is a measure of the scenario; never derive it from a setting.
- **Mechanism before numbers.** The state at the start, the condition that
  changes it, the threshold, the action. Separate start-up, normal running
  and shutdown when they behave differently.
- **Nothing hidden.** Every fact the verdict needs is visible before the
  verdict. The debrief never reveals a deciding fact that was hidden, and
  never invents one.
- **Precise verbs.** Say what is established and no more: "becomes
  eligible for traffic", not "receives traffic".
- **The proof tests the requirement.** `proofNote` says what the evidence
  shows and what it cannot show. A check that passed is evidence, not a
  promise.
- **The smallest check is complete.** Real requests through the real
  path, before, during and after; count the errors; compare with and
  without the change, under comparable conditions.
- **The fix apart from the tuning.** The fix separates the necessary
  correction from the optimisation to evaluate. `fix` says first what must
  change, then what to measure, and what each tuning depends on.
- **A counter-example.** Look for a counter-example to the key and to the
  fix: when would they be wrong? Read the decisive lines again against the
  whole diff.
- **The plain answer.** The key's reason stays the plain answer; a valid
  but harder alternative goes to `whyOthersWeaker`.
- **The tone never predicts the verdict.** Write the claim in the voice a
  real agent uses: almost always sure. A sure claim may hold, break or
  lack proof.
- **The pair points at the line.** With a twin, at least one decisive line
  of the MR is a line the twin turns, and at least one decisive line of the
  twin is a line it turned. A turned line is a line of one diff with no
  equal partner in the other, read in order; a hunk header (`@@`) is not
  counted, since it moves when a line is added. If the line you would have
  picked is not one of them, read the pair again: the key or the twin is
  off. A twin that only adds lines leaves the MR with no turned line; the
  rule then holds on the twin's side alone.
- **What you did not check.** Write what you did not check, as is, in
  `source`: "not run on a real runner", "the docs as known, not reread".
  Never write a check as passed when it was not run. `twin.check` holds
  only what you saw run during the work, never a run made for the forge.
