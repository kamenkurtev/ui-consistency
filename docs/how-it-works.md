# How it works

Each diagram draws one skill, or one part of it. The skills are what the agent
actually follows, so if this page and a skill ever disagree, the skill is right.
Words the skills use in their own sense, like *reference*, *family* or
*position*, are defined in [words.md](../skills/finding-patterns/words.md).

## The path of a request

```mermaid
flowchart LR
  R(["A request for what the end user sees"]) --> S["Sized from the request alone"]
  S -->|"a new page, a feature, a refactor"| FP["finding-patterns"]
  FP --> PL["planning"] --> IM["implementing"] --> VE["verifying"]
  S -->|"a fix or a small change"| AD["adjusting"] --> IM
  S -->|"checking code already written"| VE
```

- The agent sizes the work from the request alone, before it opens any file.
- A new page, a feature, or a refactor of which components pages are built
  from goes through all four phases.
- A fix or a small change to existing pages goes through `adjusting` instead,
  and so does a change inside a shared component the request names. It still
  ends with a check.
- Checking code that's already written is `verifying`, after
  `finding-patterns` if there's no checklist yet.
- The phases call `values`, `conventions` and `decisions` when they need them.
  `values`, `design` and `accessibility` can also be asked for on their own.
- If another process already keeps a plan for the work, the phases add to it.
- More in `finding-patterns`, step 0.

## finding-patterns

```mermaid
flowchart LR
  S0["0 · Size the work from the request alone"]
  subgraph A ["Steps 1–3"]
    direction TB
    S1["1 · The reference: named, or chosen and said"] --> S2["2 · Read it top to bottom, then left to right"] --> S3["3 · The bound and the theme"]
  end
  subgraph B ["Steps 4–6"]
    direction TB
    S4["4 · The kind, the family, the proof, the counts"] --> S5["5 · What the other pages reuse"] --> S6["6 · Values, spacing, type, what can be read and used"]
  end
  subgraph C ["Steps 7–8"]
    direction TB
    S7["7 · Decide by the order, say what settled it"] --> S8["8 · Write the checklist outside the working copy"]
  end
  S0 -->|"a new page or a refactor"| A
  S0 -->|"a fix or a small change"| AD["adjusting"]
  A --> B --> C --> PL["planning"]
```

- Before step 1, the steps and the three phases after them go on a task list.
  None is ticked off until the skill or file it names has been opened.
- The reference is the page the request names. If nobody named one, the agent
  picks the closest page and says which.
- It reads the reference part by part, including how forms are validated and
  how errors are shown.
- Each search runs on the reference first, to prove it finds what's there, and
  then on the other pages of the same kind.
- Shared components are reused and values come from the theme. A value is read
  where it renders, in a browser when a page can be opened.
- Where the pages disagree, the order below decides, and each checklist line
  says what settled it.
- Anything the new page won't have goes on a *left out* line, with who decided
  it.
- The checklist is the only thing written. It goes in a scratch file outside
  the working copy, or into the plan of a process that's already running.
- More in `finding-patterns`, steps 1 to 8.

## The order of decisions

```mermaid
flowchart LR
  subgraph P ["What a person said"]
    direction TB
    L1["1 · What the request asked for"] --> L2["2 · An override already recorded"] --> L3["3 · A page somebody named: what the page is"]
  end
  subgraph K ["What the code shows"]
    direction TB
    L4["4 · The shared piece, over a private copy"] --> L5["5 · The newest members, where no majority"] --> L6["6 · The majority, with its file spread"]
  end
  subgraph Z ["When nothing above settled it"]
    direction TB
    L7["7 · The reference the phase chose"]
  end
  P --> K --> Z
```

- The first level that applies decides. The agent says which one it was, with
  the numbers.
- A named page decides what the page is: its parts, their order, how it
  behaves. It doesn't decide whether to use a shared component, so a shared
  component wins over the named page's own copy.
- The newest pages decide only where there's no majority. In a count, more
  files beat more occurrences.
- A component next to another that does the same job on the page is written the
  same way. That comes right after levels 1 to 3, before any count.
- More in `decisions`, *The order*.

## What waits on a person

```mermaid
flowchart LR
  Q(["Something to settle"])
  Q -->|"a request that says two things, or leaves open what the page shows"| B["Reported first, as blocking"]
  Q -->|"a component not named with its place, or an extraction"| N["One question, before any plan"]
  Q -->|"a tie whose answer reaches outside the task"| T["Asked once, with a proposal"]
  Q -->|"the plan of a new page or a refactor"| Y["No code before the yes"]
  Q -->|"anything else"| O["Decided by the order, and reported"]
```

- Only the four cases in the diagram wait for an answer. The agent decides
  everything else and reports it.
- A request that says two things blocks only the parts it touches.
- A new component is asked about once: what gets created, where, which pages it
  touches, and what happens on a no.
- A smaller proposal, like a new theme value, is shown with the plan and
  accepted with its yes.
- If the person said to go ahead without waiting, the plan is still shown, but
  nobody waits for it. What it proposes holds for this task only.
- "You decide" answers the questions, not the plan. The plan still waits for
  its yes.
- The plan lists every agent the work will start, so where a tool needs
  permission to start them, the yes gives it.
- More in `decisions`, *When to ask anyway*.

## planning

```mermaid
flowchart LR
  J["Does a running process keep a plan?"]
  J -->|"yes"| A["Add the tasks into that plan"]
  J -->|"no"| W["Write a plan, never into the repository"]
  A --> T
  W --> T
  T["The tasks, in order: prove the check, accepted extractions, one task per page"]
  T --> Y["Show the plan; wait for the yes"]
  Y --> E1["Stays with us: the plan in the scratch file, then implementing"]
  Y --> E2["A story for somebody else: the plan attached to it"]
  Y --> E3["Another process runs it: its loop executes the tasks"]
```

- The first task proves the check works. An agent that won't check the pages
  checks a copy of the reference with one part changed. If it misses the
  change, the work stops.
- Each page task carries its checklist, the path of the reference, what not to
  copy from it, and the shared components and theme values to use.
- If the person decides something at the yes that goes against the order, it's
  recorded as an override, in their own words.
- Every *left out* line is shown with the plan, and again when the work is done.
- A page added later gets its checklist before any of its code.
- A fix or a small change has no plan and doesn't stop.
- More in `planning`.

## implementing and verifying

```mermaid
flowchart LR
  P["Prove the check on a planted copy, once per kind"]
  P --> W["One page per task: re-read the checklist, write region by region"]
  W --> C["The checker of the kind compares region by region"]
  C -->|"differences"| F["Fix, and check again, twice at most"]
  F --> C
  C -->|"none left, or two rounds done"| M["Mark it done, or parked with why"]
  M -->|"next page"| W
  M -->|"last page of the kind"| S["Compare all the pages of the kind together"]
```

- When there's more than one page, each is written by an agent of its own, if the
  tool has them.
- There's one checker for each kind of page, never the agent that wrote it. Any
  later change to a checked page goes back to the checker.
- If a second agent can't be started, or the person hasn't allowed one, the
  author checks its own work and says so.
- The checker compares each checklist line with the reference the request
  names. If the pages open in a browser, it also compares the computed values
  and screenshots side by side.
- It notes every difference first, then judges each by the same order. What the
  request asked for isn't a difference.
- Every report says what the check couldn't see and what it cost. No
  differences doesn't mean the page is right.
- Whatever is still open after the second round is listed for the person.
- More in `implementing` and `verifying`.

## adjusting

```mermaid
flowchart LR
  A0["A task list: the checklist, implementing, verifying"] --> A1
  A1["The positions the request names, on the pages it names"]
  A1 --> A2["What the family writes there, counted in the fixed bound"]
  A2 --> B["Under fifty files and searches, inside the pages it names?"]
  B -->|"yes"| A7["A checklist for those positions, in a scratch file"]
  B -->|"no"| FP["No longer a small change: finding-patterns, from step 1"]
  A7 --> IM["implementing"]
  IM --> VE["verifying, by an agent that did not write it, or by the author, who says so"]
```

- The agent reads only the parts the request names, and how the other pages of
  the same kind write them.
- It reads about ten files and runs about ten searches before it writes, and
  about twenty-five of each for the whole change, the check included.
- It skips the plan and the wait for a yes. It doesn't skip the order or the
  check.
- A new component the request didn't name is asked about first. One that would
  live outside the pages it names sends the work to `finding-patterns`.
- Pages that still do this part the old way are named and left as they are.
- More in `adjusting`.
