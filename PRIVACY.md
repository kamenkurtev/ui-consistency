# Privacy

UI Consistency (`ui-consistency`) doesn't collect, store or send any data.

## What it reads

- **The skills** are instructions. Your coding agent follows them in your own
  session and reads your project's files: its pages, components and theme. It
  reads them on your machine, with its own tools, like any other file it opens.
  To see how a page looks, it may open the page in a browser it already has.
- **The session hook** prints a fixed text from the plugin's own files
  (`hooks/session-context.md`) when a session starts. It doesn't read your
  project. From your environment it reads only the variables that tell it which
  tool is running it, so it can answer in that tool's format. Some installs,
  such as the one from Anthropic's directory, don't have the hook at all.

## What it writes

- Your agent writes the pages you asked for into your project. You review them
  and commit them.
- While it works, it keeps each page's checklist, and the plan when it writes
  one, in a file outside your working copy: in your tool's scratch folder or the
  system's temporary folder. The file is deleted when the work is done.
- If another tool is already running the work with a plan of its own, the
  checklists go into that plan instead, wherever that tool keeps it.
- If you hand the work to someone else as a story, the plan is attached to that
  story, wherever you keep it.
- If you ask to see a page before it's built, the drawing is one HTML file,
  written outside your working copy or where a preview tool you already run
  serves its files from.

## What leaves your machine

- Nothing goes anywhere through the plugin. It has no server, no account and no
  telemetry, makes no network request, and sends nothing to its author or
  anyone else.
- If you say a page came out wrong, or fix one by hand, your agent offers once
  to draft a report for this repository's issue form. It replaces every name
  from your project (components, files, paths, routes) with a neutral one and
  shows you the draft. You decide whether to post it, and you post it yourself.
- What your coding agent sends to its model provider is covered by that
  provider's terms, not by this plugin.

## What it doesn't touch

- It doesn't read credentials, tokens or keys.
- It doesn't ask for or handle personal data such as names, email addresses or
  postal addresses.

## Contact

Questions about this policy: open an issue at
https://github.com/kamenkurtev/ui-consistency/issues.
