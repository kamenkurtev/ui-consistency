# How it works

What the skills do, drawn. The skills are the source; each diagram names the
skill it draws.

## The path of a request

```mermaid
flowchart LR
  R(["A request for what the end user sees"]) --> S["Sized from the request alone"]
  S -->|"a new page, a feature, a refactor"| FP["finding-patterns"]
  FP --> PL["planning"] --> IM["implementing"] --> VE["verifying"]
  S -->|"a fix or a small change"| AD["adjusting"] --> IM
  S -->|"checking code already written"| VE
```

The size is decided from the request alone, before any project file is opened
(`finding-patterns`, step 0). A new page, a feature, or a refactor of which
pieces pages are built from runs all four phases. A fix or a small change to
pages that exist runs `adjusting` in place of `finding-patterns` and `planning`,
and still ends in a check by an agent that did not write it; so does a change
inside a shared piece the request names, with the piece in place of a page.
Checking code
already written is `verifying`, after `finding-patterns` where no checklist
exists yet. `design` reads a page's design, or agrees a new page's shape with
the person; `values`, `conventions` and `decisions` are invoked by the phases
when a step needs them; `accessibility` measures against a standard only when
asked or when the project states a requirement. Where another process already
keeps a spec or a plan, the phases add to it instead of writing a second one.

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

Nothing but the checklist is written while this phase runs. Before step 1 the
steps and the three phases after become a task list, one task each, each naming
the skill or file its step opens — and step 6's, the page opened, or the
browser tools tried and the rules that style it searched — and none is marked done until those are invoked, opened
or searched. A tool listed by name only that opens a page or drives a browser
is loaded with the task list's tools. The reference is the page the request names, level 3 of the order,
or, when nobody named one, the page the phase chooses and says it chose, level 7. It is read holder by holder,
down into its children, including how a form is validated and how a failure is
shown. The family is counted within its bound, and every search is first run on
the reference to prove it can see. What the other pages import is used, never
rewritten, and values come through the theme. A value is read where it renders,
on one member opened in a browser, or, where no page can be opened, from the
rules that style it searched for one that rewrites it, in every state the page
renders; the checklist then names each tool tried and what came of it. Where
the project disagrees
with itself, the order below decides, and each decision carries the level that
settled it and its numbers. A line that rests on a reference names its file
and the place in it; an older screen the work ports is read in its code, never
in a document about it. Each state the reference branches on gets a line: what
the user sees, how a check reaches it, and where it is kept. A role the design
has, or the reference and the family have, that the page will not have goes on
a *left out* line, with who decided it, never on *not copied*. A line a person
changes is rewritten in place. The checklist goes to a scratch file outside the
working copy, or into the plan or document of a process already running.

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

The first level that applies settles a position, and the decision is reported
with that level and its numbers (`decisions`, *The order*). The first three come
from a person: the request, an override a person gave, a page somebody named,
which settles what the page is and never whether to use a shared piece. Level 4
is searched as wide as the page can import from, so two of three pages
bypassing a shared piece do not outvote it, the named page's own copy included.
The newest members decide where a count has no majority, or where the project's
written rule agrees with them; more files outrank more occurrences. A piece
beside another that fills the same role on the same page is written the way that
one is, after levels 1 to 3 and before any count.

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

Four things wait on a person: the plan's yes, a request that says two things, a
question about new components and extractions, and a tie whose answer reaches
outside the task (`decisions`, *When to ask anyway*). A request that says two
things at one position, or leaves open what the page must show, is reported
first, as blocking, and only the positions it touches wait on the answer. The
question about components is asked
once, one line each: what is created, where it will live, which pages it
touches, and what a no means, which is the page written the way the project
writes it now. Where nobody can answer it, the page is written that way and the
question is reported. A proposal, such as a theme entry a value needs, is shown
with the plan and answered by its yes. A person who says to build without
waiting for the plan has given its yes in advance, which settles that task
only. A person who answers the questions only by leaving them to the agent has
answered them, not the plan, which is still shown and waits for its yes. The plan names every agent
the work will start, each page's, the one shown the planted copy and the
checker of each kind, so the yes asks for them where the harness starts an
agent only when the person asks.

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

Every page task names `implementing` and carries its checklist in the task
itself, the reference's path, what is particular to the reference and must not
be copied, and the shared pieces and theme values the page must use. The first
task proves the check:
`verifying` is run on a scratch copy of the reference with one role written
differently, by an agent that will not check the pages; if the difference is not
reported, the work stops and the check is said to be blind for it. A page without a shape, from
a design, a reference page or a tree agreed in `design`, goes back to
`finding-patterns` before the plan is shown. A person's decision at the yes that
goes against what the order produced is recorded as an override, in their own
words. Every *left out* line is shown with the plan, as what the user will not
see, and reported again when the plan closes. A page added to the work later
gets its checklist before any of its code. The phase ends in one of three ways,
said in one line. A fix or a small
change has no plan and does not stop.

## implementing and verifying

```mermaid
flowchart LR
  P["Prove the check on a planted copy, once per kind"]
  P --> W["One page per task, fresh: re-read the checklist, write region by region"]
  W --> C["The checker of the kind compares region by region"]
  C -->|"differences"| F["Fix, and check again, twice at most"]
  F --> C
  C -->|"none left, or two rounds done"| M["Mark it done, or parked with why"]
  M -->|"next page"| W
  M -->|"last page of the kind"| S["Compare all the pages of the kind together"]
```

The checker is one agent per kind of page, or per group of a kind too large for
one agent, not the agent that wrote the page and not the one shown the
planted copy; any change to a checked page after its check, whoever makes it,
goes back to it. Where the harness starts an agent only
when the person asks and nobody did, or no separate agent can be started, the
author runs the check and says plainly that it checked its own work. The person
hears one line when a check starts and one when it reports. The checker is
given the request in the person's words and their decisions, and checks that
each line rests on the reference the request names, read where the line cites
it. It reads the checklist and the page
first, and the project only where they do not answer. It notes every difference
first, the uncertain ones included, then judges each by the order the page was
built from, and reports only what differs, with what the reference and the rest
of the project do instead. A difference the request asked for is not a
deviation, and one a person's decision settled is reported apart, naming the
decision. A state the check could not reach is named with what reaching it
needs. Where the pages can be opened in a browser, it also compares what
renders: the computed values, and a screenshot of the same region of each, side
by side. A checklist that says no page could be opened, while the checker has a
tool that opens one, is reported as a correction of the checklist: the old
line, the new line and what showed it. Where nothing was rendered, what only
rendering shows is a list a person can close, each item with its state,
position, expected value and how to read it. Every report
names what the check could not see, what the next check will read again, and
the cost: no differences never means the page is right. The agent shown the
planted copy reads nothing outside it and recounts no line; a line it doubts
goes to the checker of the pages. What a second round still reports is
listed in the checker's words, not fixed a third time. The final report names the
proof: what was planted, and whether it was caught.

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

Before step 1 a small change makes a task list of three, its checklist,
`implementing` and `verifying`, and none is marked done until what it names is
done: the checklist written, or the skill invoked and carried out. It reads
about ten project files and ten searches before `implementing`, and about twenty-five of each for the whole change, the checks
included; each agent is given the budget left and reports its own count, and
past fifty it is no longer a small change. It skips every position the change
does not touch, the plan, and
the stop for a yes. It never skips the proof that a search can see, the order,
or the check, whose proof is one plant at a changed position, once for the
change. It is run by an agent that did not write the change; where the harness
starts an agent only when the person asks and nobody did, the author invokes
`verifying`, checks the change as it says and says so. A new component in a page's own
files that the request did not name with its place is asked about first; one that would live
outside the pages it names sends the work to `finding-patterns`. The checklist's
lines take the forms the whole phase's do. It names the pages still writing a
position the old way, and the change leaves them as they are. A change that
goes into a story is attached the way a plan's story is.
