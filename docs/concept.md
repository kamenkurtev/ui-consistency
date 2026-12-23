# The concept

Why the plugin exists, why it's built the way it is, and what it doesn't do.
How each step runs is in [how-it-works.md](how-it-works.md).

## What it is

Every app with a few pages already has a design system, whether or not anyone
wrote it down. It's in the components the pages import, the theme, the spacing
the pages share, and the way forms validate and show errors. The team knows it
from working in the code. A coding agent doesn't, and nothing in the repository
tells it.

The plugin has the agent read that system from the code at the moment it writes
a page. Nothing has to be exported or kept up to date for it.

We call this way of working **Design-Driven Development**. What the end user
will see drives the code, the way tests drive it in test-driven development.
The page is read before it's written, so it comes out like the rest the first
time and doesn't need fixing in review.

The agent reads the design wherever it is:

- **A design for the page**, such as a picture or a described screen. Its
  layout is followed and its values are matched to the theme. A value the
  theme doesn't have is proposed as a new entry.
- **A `DESIGN.md`** that describes the design system in words, read together
  with the theme.
- **The pages already built.** This is the usual case.

## The problem

An agent knows frameworks and component libraries in general, but it doesn't
know this project. So it writes pages that work and still look wrong:

- the right button with the wrong variant, size or colour, because it never
  checked how the other pages use that button in that place;
- its own form validation, where the project uses a library on almost every
  page;
- a new way of catching and showing errors, on every page it writes;
- a hardcoded colour or margin where the project has a theme;
- the same snippet pasted again where it should have become a component.

All of these render and pass review, and linters and type checkers have nothing
to say about them. Each one is small, but it stays, and the next page gets
copied from this one. The right answer is only in the repository and in the
team's heads.

## What was tried first

Telling the agent. A thirty-page refactor came with a plan naming exactly which
components to use, and the pages still came out different. Nothing checked page
fifteen against the plan.

Then programs: parsers, checks, inventories. They grew to thousands of lines,
kept being wrong on the next project, and debugging them took the time they
were meant to save.

## How it's built

The plugin is a set of skills that the developer's own agent follows, and
nothing else. The agent can already read code. The skills tell it where to
look, what to count and how to decide, and it does the looking with its own
tools.

The work goes through four phases, whether or not a planning process such as
superpowers is running:

1. **Find the pattern.** Read a reference page from top to bottom and left to
   right, check what the other pages reuse and how, take values from the theme,
   and write the page's structure as a checklist.
2. **Plan.** One task per page, each with what it takes to check it.
3. **Implement.** One page at a time, from its checklist, each in a fresh
   context when there are several.
4. **Verify.** A separate agent compares each page with the reference, part by
   part, and then all the pages together. If a second agent can't be started,
   or the person hasn't allowed one, the author checks its own work and says
   so.

A fix or a small change to existing pages has a shorter phase of its own. It
reads only the parts it touches, on those pages and across the others.

The phases call on five more skills. `values`, `design` and `accessibility` can
also be asked for on their own:

- `values`: the theme, spacing, type and elements;
- `conventions`: how to count what the pages do;
- `decisions`: the order that settles a choice;
- `design`: a page's design, or its shape agreed in words when there's nothing
  to follow. It draws the page only when asked;
- `accessibility`: a standard, checked only when someone asks or the project
  requires one.

If another process is running the work and keeps a spec or a plan, each phase
adds to it instead of starting its own. A plan left over from an earlier run
counts as neither the request nor an override: the agent works its counts and
decisions out again from the code.

## The ideas behind it

### Skills name roles, the project fills them

Every page has the same roles: something that holds the page, a header, a
content area, fields, a submit button, a way to show an error. Every technology
fills them with different things, such as a framework component, a custom
element, a partial, or a block of markup with a shared class. So the skills talk
about roles and read from the project what fills each one. A project in plain
HTML and CSS goes through the same phases.

### A page someone names counts for more than a count

A counter can't tell eight pages sharing a convention from eight pages sharing
a mistake. So a person names the page to follow, and counting only separates
what repeats from what belongs to that one page. A count also needs two more
facts before it means anything:

- **Where the component sits.** In one app, 10 of 18 buttons were full-width,
  which looks like no rule at all. By position it was 10 of 10 in the content
  area and 0 of 4 in toolbars.
- **How many files.** Four identical buttons in one file are one page's habit.

Naming a page settles what the page is: its parts, their order, how it behaves.
It doesn't settle whether to use a shared component. The named page may be
older than that component, and copying its own version would bring back the
drift the plugin is there to stop. So the shared component wins, and the agent
says so in one line.

### The agent decides, and says why

When the reference and the rest of the project agree, the agent goes with them.
When they don't, a fixed order settles it:

1. what the request asked for;
2. an earlier override (see below);
3. a page someone named;
4. a shared component over a page's own copy;
5. the newest pages, when there's no majority;
6. the majority, and how many files it spans;
7. the reference the agent chose.

Each decision is reported with the level that settled it and the numbers.

Every question is something a person has to settle by hand, and a tool that
keeps asking gets switched off. So only four things wait for an answer:

- the plan, before any code;
- a request that says two things about one part, or doesn't say what the page
  should show. It's reported as blocking, and only the parts it touches wait;
- a tie in the order whose answer changes code outside the task;
- a component the request didn't name with its place, or code moved into a new
  one. It's asked on its own, with what it touches.

Smaller proposals, such as a new theme value, and contradictions the project
already has are reported with the plan.

### Overrides

Sometimes most pages are wrong on purpose: the project is halfway through a
change and the majority is still the old way. *Submit buttons are full-width
from now on, even though most pages still make them auto width.* No count can
get there, so a person says it, and that's an override. It ranks just below the
request and above a named page, because it's about one thing while a named page
points at a whole page.

An override is the only thing a task can't work out again on its own, so it's
the only thing kept. It goes wherever the running process already records
decisions, never into a file of the plugin's own. If there's no such place, it's
reported with the result and has to be said again next time. The agent never
records an override nobody gave.

### Every plan carries its check

What failed before was a plan that nothing checked. Here every page task carries
its checklist, what not to copy from the reference, and a check by an agent that
didn't write the page. Before the pages are checked, the check itself is tried
on a copy of the reference with one difference planted, once for each piece of
work and kind of page, to show that it catches it.

### Every phase says what it didn't read

"Found nothing" can mean the pages match, or that nothing was looked at. So
every phase says what it read, whether it sampled, and what it couldn't make
sense of.

### Nothing is kept that can be worked out again

A count is true of the code when it was read, and the code moves on. Saved to a
file, it becomes something to review, keep in step across branches and find out
of date, and a stale count nobody notices is worse than none. Everything the
order settles can be worked out again from the same code, so a task keeps
nothing once it's done. Overrides are the one exception.

## What it writes down

- **A checklist** for each page task: the page's structure in reading order,
  each line with the project's own component, how it's written and what settled
  it. If no plan holds it, it goes in a scratch file outside the working copy,
  so it survives when the conversation is compacted. It goes when the task
  does.
- **A plan**, only when no other process has written one, only while the work
  runs, and never in the project's repository. It ends in one of three ways:
  - the agent does the work: the plan stays in the scratch file with the
    checklists and is deleted when the work is done;
  - the work becomes a story for someone else: the plan is attached to it,
    complete enough for a developer who wasn't in the conversation and doesn't
    have the checkout;
  - another process is running: the tasks go into its plan.

  When the work is done, the agent reports any override and every part the new
  page leaves out.
- **A drawing of the page**, only when someone asks to see it: one
  self-contained file outside the working copy, drawn with the project's values
  and labelled with its own components. Nothing is ever read back from it.

## What this is not

- **The whole job.** Whatever process is running keeps the plan, the tests and
  the logic. This plugin makes what the end user sees come out like the rest of
  the project, so nobody has to fix it by hand afterwards.
- **A test suite.** It writes no tests and never runs any.
- **A linter.** It has no opinion on your code in general.
- **A design-system opinion.** It follows your project's own vocabulary.
- **A gate.** It never fails a build.
- **A program.** No parser, no network, no telemetry, no account, no key.
- **For sale.** It's free and open source.
