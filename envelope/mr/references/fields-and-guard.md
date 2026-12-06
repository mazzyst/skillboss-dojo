# mr — reference: the case's fields, the guard and the output

Read by step 5, GUARD, and step 8, DOOR, of the MR skill: [../SKILL.md](../SKILL.md).

## The case, its fields and its limits

- `author`: `AI_AGENT` when an agent wrote the change, `DEVELOPER` when
  the person did.
- `title` at most 120 characters, `filePath` at most 200, `fileFormat` at
  most 32.
- `requirement` at most 240, `context` at most 600, `claim` at most 240,
  `evidence` at most 400, `scope` at most 240.
- `diff`: 4 to 30 lines, each at most 200 characters. Each line starts
  with a space, `+`, `-` or `@@`.
- `reasons`: exactly three for each of `MERGE`, `CHANGES` and `PROVE`,
  each at most 200 characters, all nine different.
- `key`: `verdict`, `reasonIndex` (0 to 2), `decisiveLines` (the indexes
  of changed lines, from 0), `decisiveCondition` at most 200,
  `smallestCheck` at most 240, `whyOthersWeaker` at most 400, `source` at
  most 240.
- The ticket standard's fields. The forge takes a case without them; this
  skill always writes them. With a ticket, `scope` is the question "Does
  this MR meet the ticket's acceptance criteria?": the criteria decide.
  - `ticket.title` at most 120 characters, shaped `KEY-12 · Type · what it
    is about`, the type one of `Bug`, `Task`, `Improvement`,
    `Investigation`. The key is a rewritten project key.
  - `ticket.history` up to 4 lines, each at most 200: what happened
    before, oldest first.
  - `ticket.comment`: `author` at most 60 and `text` at most 300.
  - `ticket.criteria` 1 to 4, each at most 160.
  - `pipeline` 1 to 6 steps: `name` at most 60, `status` one of
    `passed`, `failed`, `skipped`, `detail` at most 120.
  - `promises` 2 to 3, each at most 120: the claim, cut into what it
    promises.
- In the key, read only after the lock:
  - `criteriaChecks`: one per criterion, `met`, `unmet` or `unproven`,
    its `note` at most 240.
  - `promiseChecks`: one per promise, `holds`, `broken` or `unproven`,
    its `note` at most 240. They agree with the verdict: for `MERGE`
    every promise holds; for `CHANGES` at least one is broken; for
    `PROVE` none is broken and at least one is unproven.
  - `trap` at most 240: why the wrong answer looks right.
  - `lineNotes`: by the index of a diff line that is not `@@`, each at
    most 240.
  - `lessonName` at most 80.
  - `fix`, `proofNote` and `ticketNote` at most 300 each: the
    correction, what the evidence showed, what the ticket asked.
- `twin`, optional: `diff` under the same rules as the MR's, with one to
  four lines turned from it; `key` with `verdict` (another than the MR's),
  `reasonIndex` (0 to 2, among the same nine reasons, never the longest),
  `decisiveLines` (changed lines of the twin's diff, one of them a line it
  turned, when it turned one) and `decisiveCondition` at most 200. The forge keeps the twin
  with the key: nobody reads it before the editor does.
  - `twin.check`, optional: `mr` and `twin`, each `failed` or `passed`.
    It says what you saw the smallest check do on each side, during the
    work: the key's `smallestCheck`, run in this conversation (rung 1). A
    result read in a log, a pipeline or a code host is not one. The two
    differ, and a side whose verdict is `MERGE` is `passed`.
    Leave it out when you saw nothing run. It holds these two words and
    nothing else: never a command, a path or an output.
- `theme`, in the file only: one of `agile`, `git`, `k8s`, `cloud`,
  `ci-cd`, `sre`, `security`.

## The guard, run before anything is shown

Pure text checks, on this machine. No network, no program to install.

Refuse any text field that matches one of these patterns (the SkillBoss
Pre-flight redaction patterns, quoted from the source):

```text
A[KS]IA[0-9A-Z]{16}
sk-(?:proj-)?[A-Za-z0-9_-]{20,}
gh[posru]_[A-Za-z0-9]{20,}
github_pat_[A-Za-z0-9_]{20,}
AIza[0-9A-Za-z_-]{20,}
xox[baprs]-[A-Za-z0-9-]{10,}
eyJ[A-Za-z0-9_-]{8,}\.[A-Za-z0-9_-]{8,}\.[A-Za-z0-9_-]{8,}
:\/\/[^\s/:@]+:[^\s/:@]+@
BEGIN[A-Z ]*PRIVATE KEY
(?<![A-Za-z0-9/+=])(?=[A-Za-z0-9/+]*[A-Z])(?=[A-Za-z0-9/+]*[a-z])(?=[A-Za-z0-9/+]*[0-9])[A-Za-z0-9/+]{40}(?![A-Za-z0-9/+=])
(?:[Kk]ey|KEY|[Tt]oken|TOKEN|[Ss]ecret|SECRET|[Pp]assword|PASSWORD)["':= ]{1,4}[0-9A-Fa-f]{8}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{12}
```

Then the second layer, for keys no pattern knows. Split each field on
this pattern:

```text
[\s/\\.,;:()\[\]{}"'=<>|_*\-–—]+
```

Refuse the field if any piece is 24 characters or longer, holds at least
one letter and one digit, and has an entropy of 3 or more. Entropy says how
random a piece looks: for each distinct character, take its share `p` of
the piece, and add up `-p × log2(p)`.

Do not match the first layer's patterns in your head. Give the draft on
standard input to a tool the machine already has, `grep -P` or `perl`,
one pattern at a time, and read line numbers only, never the match:
`grep -nP '<pattern>' | cut -d: -f1`. If the machine has neither, read
each field yourself and write "patterns read, not run" in `source`.

Every text field must be one line with no markup. It must match:

```text
^[^\n\r<>]*$
```

A diff line is one line too, but it may hold `<` and `>`: code needs them.

Before you write the file, measure the nine reasons. The key's reason must
not be longer than every other one, and neither must the twin's. If one is,
shorten it or lengthen a wrong one, and keep each of them true.

Run every diff check on the twin's diff, and refuse a twin whose verdict
is the MR's own, whose diff is the MR's own, or which turns more than four
lines. Refuse a key that points away from the pair: the MR has turned
lines and none of them is decisive, or the same on the twin's side.
Refuse a `check` whose two results are equal, or whose `MERGE` side is
`failed`.

The rules:

- A hit is refused by field path, never by value: `body.diff[7][credential-shaped]`,
  `body.context[markup]`, `body.reasons.MERGE[1][too-long]`.
- A decisive line that is not a changed line is `body.key.decisiveLines[0][not-changed]`.
  A key whose reason is the longest of the nine is `body.key.reasonIndex[longest]`.
- A field of the standard is refused the same way: `body.ticket.title[shape]`,
  `body.key.criteriaChecks[count]` when the checks and the criteria differ
  in number, `body.key.promiseChecks[verdict]` when the checks disagree
  with the verdict, `body.key.lineNotes[0][not-a-line]` on a hunk header.
- A twin is refused the same way: `body.twin.key.verdict[same]`,
  `body.twin.diff[unchanged]`, `body.twin.diff[too-far]`,
  `body.twin.key.reasonIndex[longest]`,
  `body.key.decisiveLines[not-turned]`,
  `body.twin.key.decisiveLines[not-turned]`, `body.twin.check[values]`,
  `body.twin.check[equal]`, `body.twin.check[merge-failed]`.
- A refusal removes the field's text and asks the person to rewrite it
  with you. It never guesses a safe version.

## The output

```json
{
  "schema": "skillboss.envelope/1",
  "kind": "mr",
  "theme": "ci-cd",
  "body": {
    "author": "AI_AGENT",
    "title": "Cache the dependencies in the test job",
    "filePath": ".github/workflows/test.yml",
    "fileFormat": "YAML",
    "requirement": "Every pull request waits on the test job, and most of that job is the dependency install. Make the install faster, with no change to the versions the tests run on.",
    "context": "The repository uses npm with a committed package-lock.json. The test job runs on every pull request, on ubuntu-latest, and installs with npm ci today, with no cache.",
    "ticket": {
      "title": "CI-58 · Improvement · Cut the dependency install time in the test job",
      "history": [
        "Raised at the last retro: the test job is the slowest check on a pull request."
      ],
      "comment": {
        "author": "Tech lead",
        "text": "Keep the full test suite on every pull request: we save time on the install, never by skipping tests. One cache per runner OS is fine."
      },
      "criteria": [
        "The test job installs the exact versions package-lock.json names, on every run.",
        "A run that restores the cache installs faster than a run without it, on the same runner image.",
        "The whole test suite still runs on every pull request."
      ]
    },
    "diff": [
      "@@ -12,8 +12,11 @@ jobs:",
      "   test:",
      "     runs-on: ubuntu-latest",
      "     steps:",
      "       - uses: actions/checkout@v4",
      "+      - uses: actions/cache@v4",
      "+        with:",
      "+          path: node_modules",
      "+          key: deps-${{ runner.os }}-${{ hashFiles('package.json') }}",
      "-      - run: npm ci",
      "+      - run: npm install",
      "       - run: npm test"
    ],
    "claim": "The cache cuts the install time, and the versions do not change.",
    "promises": [
      "The cache cuts the install time.",
      "The versions the tests run on do not change."
    ],
    "evidence": "Two runs on this branch: the second one restored the cache and passed.",
    "pipeline": [
      {
        "name": "test, run 1",
        "status": "passed",
        "detail": "Cache not found for the key; the cache was saved at the end of the job."
      },
      {
        "name": "test, run 2",
        "status": "passed",
        "detail": "Cache restored from the same key; the suite passed."
      }
    ],
    "scope": "Does this MR meet the ticket's acceptance criteria?",
    "reasons": {
      "MERGE": [
        "Two green runs show the cache restores and the tests pass.",
        "Caching node_modules is a common pattern, the scope is small, and the tests still run on every pull request.",
        "The install command change is cosmetic: npm install and npm ci do the same."
      ],
      "CHANGES": [
        "The key hashes package.json, not the lockfile, and npm install can move versions.",
        "The cache step should come after the install, not before it.",
        "The test job needs a timeout before this merges."
      ],
      "PROVE": [
        "Ask for a run where package-lock.json changed, to see the cache refresh.",
        "Ask for timings before and after, to show the install got faster.",
        "Ask which runner image the cache was tried on."
      ]
    },
    "key": {
      "verdict": "CHANGES",
      "reasonIndex": 0,
      "decisiveLines": [
        8,
        10
      ],
      "decisiveCondition": "The cache key ignores package-lock.json and npm install may resolve new versions, so the versions can move while the cache says nothing did.",
      "smallestCheck": "Change one version in package-lock.json only, run the job twice, and compare the cache key and the installed version.",
      "whyOthersWeaker": "Two green runs say the cache restores, not that the versions hold. Timings show speed, not versions. The order of the steps is right: the cache restores before the install.",
      "source": "Written for this skill. Docs as known: npm v10, npm-ci and npm-install; actions/cache v4, its npm example keyed on package-lock.json. Not checked: a run on a real runner.",
      "criteriaChecks": [
        {
          "status": "unmet",
          "note": "npm install may resolve other versions than the lockfile, and the key changes with package.json only."
        },
        {
          "status": "unproven",
          "note": "Two runs show a restore; no timing compares a run with the cache and one without it."
        },
        {
          "status": "met",
          "note": "npm test still runs after the install, unchanged."
        }
      ],
      "promiseChecks": [
        {
          "status": "unproven",
          "note": "No timing is shown, only that the cache restored."
        },
        {
          "status": "broken",
          "note": "When package-lock.json and package.json disagree, npm install rewrites the lockfile and installs other versions; npm ci stops instead."
        }
      ],
      "trap": "Two green runs look like proof that nothing moved, but a cache that restores says nothing about which versions it holds.",
      "lineNotes": {
        "8": "The key hashes package.json only: a change in package-lock.json alone keeps the same key, and the old folder comes back.",
        "10": "npm install updates package-lock.json when it disagrees with package.json; npm ci stops with an error and installs the lockfile as written."
      },
      "lessonName": "A cache key that leaves the lockfile out",
      "fix": "Necessary: run npm ci again, so the lockfile decides the versions, and key the cache on package-lock.json. To evaluate: npm ci removes node_modules before it installs, so cache the npm cache folder instead, then measure the gain.",
      "proofNote": "The two runs show the cache restores and the suite passes on what was installed. They do not show which versions those were, nor a run where package-lock.json changed.",
      "ticketNote": "Criterion 1 asks for the lockfile's versions on every run. The claim says the versions hold, and nothing in the evidence shows it."
    }
  }
}
```

Saved at .skillboss/mr-ci-cd-2026-10-22.json.
