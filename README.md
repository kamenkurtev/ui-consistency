# ui-consistency

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kamenkurtev/ui-consistency/main/docs/images/demo-dark.gif">
    <img src="https://raw.githubusercontent.com/kamenkurtev/ui-consistency/main/docs/images/demo-light.gif" width="720" alt="A request to add vehicles like the couriers, the agent's own notes from the run, then the existing Couriers page and the Vehicles page the agent wrote">
  </picture>
</p>

**ui-consistency** is a plugin for Claude Code, Codex, Cursor, Copilot CLI and
Gemini CLI. Before your coding agent writes a new page, it reads how your
existing pages are built, so the new one can be written the same way.

## Why

Coding agents write UI code that works but often doesn't match the rest of the
app. A new page uses a different button variant than every other page. It
hardcodes `#c62828` although your theme has `--color-danger`. It validates the
form itself instead of using the helper the other forms import, and shows errors
in a toast where the rest of the app uses an inline message. None of this breaks
the build or fails a lint, so it turns up in code review and gets fixed by hand.

Your project already has the answers. They're in the components your pages
import, in the theme, and in the helpers you've written. The agent just doesn't
look at them before it starts writing, and that's the step this plugin adds. We
call this way of working Design-Driven Development: what the user will see drives
the code, the way tests drive it in TDD.

## What it does

<p align="center">
  <img src="https://raw.githubusercontent.com/kamenkurtev/ui-consistency/main/docs/images/parts.svg" width="720" alt="The agent reads your pages part by part and writes the new page the same way">
</p>

When you ask for a new page or several, a new feature, or a change across many
pages, the agent works in four steps:

1. **Read.** It reads the page you pointed at, or the closest similar page if
   you didn't name one, and notes how each part is built: layout, components,
   theme values, form validation, error handling. Then it checks how the other
   pages handle the same parts.
2. **Plan.** It writes a checklist for each new page and shows you the plan
   before writing any code.
3. **Build.** It writes the pages one at a time, following the checklists.
4. **Check.** A second agent compares each new page with the reference, part by
   part, and opens it in a browser if it can. Before it checks your pages, the
   check is tried on a copy with one deliberate mistake, to make sure it catches
   it. If your setup can't start a second agent, or you haven't allowed one, the
   first one does the check and tells you so.

Every new page goes through all four steps. The plan is skipped only for a small
edit to a page you already have, such as a label, a field or a button. The agent
then reads just that part and how the other pages write it, makes the change,
and checks it.

When your pages disagree with each other, the agent decides on its own, in a
fixed order: what you asked for comes first, then a decision you overruled
earlier, then the page you named, then a shared component over a page's own
copy, then what most pages do. It tells you
what it chose and why, with numbers such as "3 of 4 pages use the shared error
helper". [docs/how-it-works.md](docs/how-it-works.md) has a diagram of each step.

## When it asks you

The agent stops and waits for you in four cases:

- before writing any code, so you can approve the plan;
- when your request says two different things about the same part of the page,
  or doesn't say what the page should show. Only that part waits for your
  answer;
- when two choices are tied and the answer would change code outside the task;
- before it creates a component you didn't ask for, or moves existing code into
  a new one. It tells you what that would touch.

Everything else it decides and reports.

## Designs

If the page has a design (a mockup, a screenshot, a described screen, or a
`DESIGN.md` in your project), the agent follows its layout and maps its colours
and spacing to your theme. When the theme has no matching value, it suggests
adding one. If there's no design and no similar page to follow, it first agrees
the page structure with you in plain text, and draws a preview only if you ask.

## Good to know

- It works with any UI stack: React, Vue, Angular, Svelte, plain HTML and CSS.
  The skills describe what a part of the page does (page header, submit button,
  error message) and never name a specific library's components.
- There's nothing to configure: no config file, no exported tokens, no component
  catalogue to keep up to date. It reads your source code every time.
- It fits into what you already use. If a workflow like
  [superpowers](https://github.com/obra/superpowers) has already written a plan,
  it adds its steps to that plan instead of making a second one. It doesn't
  write tests.
- The plugin is Markdown skills plus a short session hook that tells the agent
  which skills to use and in what order. No API key, no Node, nothing to
  install. Installs from Anthropic's directory and from Codex's `release` branch
  leave the hook out, and the agent finds the skills by their descriptions.

## Installation

### Anthropic's directory

The plugin is listed in Anthropic's directory. Add it from claude.ai, Cowork or
the desktop app, and Claude Code loads it as `ui-consistency@synced` with no
marketplace to add. This copy has no session hook, because the directory holds
back command hooks from publishers it hasn't verified. To get the hook, install
from the marketplace below.

### Claude Code

In a session:

```
/plugin marketplace add kamenkurtev/ui-consistency
/plugin install ui-consistency@kkurtev-plugins
```

From a terminal:

```
claude plugin marketplace add kamenkurtev/ui-consistency
claude plugin install ui-consistency@kkurtev-plugins
```

### Gemini CLI

```
gemini extensions install https://github.com/kamenkurtev/ui-consistency
```

### Codex

```
codex plugin marketplace add kamenkurtev/ui-consistency --ref release
codex plugin add ui-consistency@kkurtev-plugins
```

Codex reads `.codex-plugin/plugin.json` and gets the skills. The `release`
branch has no hook. To get the session hook, add the marketplace without
`--ref release`, and Codex installs from `main` and runs `hooks/hooks.json`.

Codex runs a plugin's hook only after you trust it. On the first start it warns
that a hook needs review: open `/hooks`, review the plugin's `SessionStart` hook
and trust it. From then on, every session knows which skills to use and in what
order. In a clean Codex session, *Add a returns page like the orders page*
started `finding-patterns` before any page code was written.

### GitHub Copilot CLI

```
copilot plugin install kamenkurtev/ui-consistency
```

Copilot CLI reads `plugin.json` and loads the skills from `skills/` and the
session hook from `hooks/hooks.json`. This install hasn't been tried end to end
yet.

### Cursor

Cursor reads `.cursor-plugin/plugin.json`. Install it the way Cursor's plugin
instructions describe, pointed at this repository.

### Anything else

Point your tool at `skills/` and `USING.md`. Nothing in them is specific to one
tool, and `USING.md` has the words to hand each step to an agent.

## The skills

The agent picks them up on its own, so you don't need to name them.

- **finding-patterns**: how pages like this one are built in your project
- **adjusting**: a small change to a page you already have, written the way the
  other pages write it
- **planning**: one task per page, each with its checklist
- **implementing**: one page at a time, from its checklist
- **verifying**: a second agent compares each page with the reference. If none
  can be started, or you haven't allowed one, the agent that wrote the page
  checks it and tells you so
- **design**: follows a design for the page, or agrees its structure with you in
  words, and draws it only when you ask
- **values**, **conventions**, **decisions**: used by the others when a step
  needs them. They cover your theme and scales, counting what your pages do,
  and the order that settles a choice
- **accessibility**: optional. It checks against a standard only when you ask,
  or when your project requires one

## The checklist and the plan

Each new page gets a checklist. It lists the parts of the reference page in the
order you see them, how each one is built, and what settled it. Here is a
shortened one. Yours has your own component names where this one has roles:

~~~~markdown
new form page, following a form page — from <the page you named>,
4 of the 5 form pages in <your app> are built the same way, read 2026-08-30
rendered: <the page you named> opened in a browser — none

- [ ] page layout — <your layout component> — 4 of 4, 4 files
- [ ] title one level down, in the toolbar — 4 of 4, 4 files
- [ ] form — <your validation approach>, not its own — 4 of 4, 4 files
- [ ] field — label tied to it, error under it, through <your field> — 8 of 8
- [ ] submit — <your button>, full-width, in the content area — 3 of 4,
      across 4 files
- [ ] request failure — <your shared error helper>, not a new message box —
      the shared component wins over the copy in <a page>
- [ ] colour and spacing from the theme, no hardcoded values
- [ ] not copied from <the page you named>: <what only that page has>
~~~~

Each line says how the part is built, so the second agent has to open the page
to tick it. Each count says how many files it was found in, because four
identical buttons in one file are one page's habit, not a convention.

Nothing is saved in your repository. The counts describe the code at the moment
it was read and would go out of date. If no plan holds the checklist, it goes in
a scratch file outside your working copy, so it survives when the conversation
is compacted.

The plan goes to one of three places, and the agent tells you which:

1. **The agent does the work.** The plan goes in a scratch file outside your
   working copy, next to the checklists, and is deleted when the work is done.
2. **The work becomes a story for someone else.** The plan is attached to the
   story, with enough detail that a developer who wasn't in the conversation
   could build the pages from it.
3. **Another process is already running.** Its tasks go into that process's
   plan, and no second plan is written.

When the work is done, the agent reports any decision you made against its
usual order, and every part of the reference the new page leaves out.

## Three things worth saying

Most of the time you don't need to say anything. These three sentences change
what the agent does.

**Name a page.**

> *Add a returns page like the orders one.*

The agent follows that page, even where other pages are built differently. This
helps in a codebase that has changed style over the years. If you don't name a
page, it picks the closest one and tells you which.

The page you name decides which parts the new page has, in what order, and how
it behaves. A shared component still wins over that page's own copy. If the
orders page builds its own error box and 3 of 4 pages use the shared error
helper, the agent uses the helper and tells you why.

**Overrule a decision.**

> *Submit buttons are full-width from now on, even though most pages still make
> them auto width. We're halfway through changing it.*

Only a request for the task in hand outranks it: it comes above the page you
named and anything the agent counted. If your process records decisions
somewhere, such as a spec, a plan or a design document, the agent writes it
there and it holds until someone changes it. If not, the agent reports it with
the result, and you'll need to say it again next time.

**Ask to see it first.**

> *Show me how the returns page will look.*

Before writing any code, the agent draws one static page with your project's
spacing, type and colours, labels each region with the component that will fill
it, and opens it in your browser. Ask for two or three layouts and it draws them
on the same page. It draws only when you ask, and the values still come from your
theme, not from the drawing.

## What it doesn't do

It isn't a linter or a CI check, and it doesn't fail a build. It has no opinion
on whether your design system is good. Its one question is whether a page looks
and behaves like the rest of your project. The reasoning behind the design is in
[docs/concept.md](docs/concept.md).

## Feedback

**ui-consistency** is under active development and is built entirely with Claude
Code. If a page comes out wrong, please
[open a report](https://github.com/kamenkurtev/ui-consistency/issues/new?template=a_page_came_out_wrong.yml).
Your agent can draft it for you, with your project's names replaced. If the
plugin is useful to you, a star helps other people find it.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and the
[code of conduct](CODE_OF_CONDUCT.md). Please report a vulnerability privately,
as [SECURITY.md](SECURITY.md) describes.

## Updating

In Claude Code, run `/plugin marketplace update kkurtev-plugins`.
[RELEASE-NOTES.md](RELEASE-NOTES.md) lists what each version changed.

## License

MIT, see [LICENSE](LICENSE). Provided as is, without warranty of any kind.

The animation at the top runs on refine's
[finefoods example](https://github.com/refinedev/refine/tree/main/examples/finefoods-antd),
also MIT: Couriers is the example's own page, and the agent wrote Vehicles in
it. The example's logo is cropped out.

The plugin collects, stores and sends no data. See [PRIVACY.md](PRIVACY.md).
