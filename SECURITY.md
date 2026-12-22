# Security policy

## Reporting a vulnerability

Report it privately, through GitHub's form:
https://github.com/kamenkurtev/ui-consistency/security/advisories/new

Only the maintainers can read what you send there. Please don't open a public
issue for a vulnerability. An issue is public as soon as it's filed, and GitHub
keeps whatever is edited out of it later.

Tell us what an attacker controls, what the agent or the hook then does, and the
smallest repository or input that shows it. You don't need to send a fix.

## What to expect

- We'll acknowledge the report within seven days.
- Within fourteen days after that, we'll tell you whether we could reproduce
  it, or why it's out of scope.
- If it's confirmed, the fix goes to `main` in a new version, with an advisory
  that credits you unless you'd rather not be named. Installed copies update
  when that version is released.

There's no bounty. The dates are what we aim for, and we can't guarantee them.

## What counts

The skills send an agent to read a project it has never seen and act on what it
finds there. So what matters most is text in that project, in a file, a comment
or a component's prop, that the agent ends up following as an instruction, and
anything that lets the project's contents reach outside it. The session hook
(`hooks/session-start`) and what it puts into a session count too.

Only the latest version is supported. A report against an older one is welcome
if it still reproduces on the latest.

## Out of scope

- A vulnerability in the agent or tool running the plugin. Report that to its
  vendor.
- Findings from automated scanners that don't show any impact.
