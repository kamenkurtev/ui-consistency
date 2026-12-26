# The checklist

**Read when:** writing the checklist (`finding-patterns` step 8), building
against it (`implementing`) or walking it (`verifying`).

A checklist is **the page's own tree turned into questions, in the order the
page is read.**

- Where it is written is `finding-patterns` step 8: a file outside the working
  copy, which `planning` writes its plan into and which is deleted with the
  work. Write nothing measured to a file that outlives the work.

## Contents

- The shape
- Every item carries how, not whether
- Which positions get a line
- A snapshot, and the code wins

## The shape

````markdown
<page> against <kind> (<what decided the kind>) — from <reference>, <n> members
of <m> candidates in <the bound>, read <date>
rendered: <the member opened, in what state; or each browser toolset tried,
by name, what came of it, and the rules that style its values searched> —
<each value that renders other than written, with the rule and the positions it reaches; or none>

- [ ] <role> — <the project's piece>, <how it is written> — <what settled it>
- [ ] <role> — <the project's piece>, <how it is written> — <what settled it>
- [ ] while <state> — <what the user sees>; reached by <how>; <where it is
      kept, and how long it lasts>
- [ ] not copied from <reference>: <what only it has among the members; and
      anything it hand-writes that the project has a shared piece for>
- [ ] left out: <a role the design, or the reference and the family, have that
      this page will not have> — <who decided it, in their words>
````

- One line per position, in the order the page is read: the outermost holder
  first, then inward and left to right, then what the user sees happen.
- In the first line, *n* is the family counted and *m* the pages considered
  before non-members were removed (`ui-consistency:conventions`, *Which pages
  are the family*).
- **The second line is `finding-patterns` step 6's reading of what the family
  renders** (`ui-consistency:values`, *Every subject: the same rules*). Fill it
  before any line that takes a value from classes.
- If no page could be opened, the second line names each browser toolset tried,
  by name, and what came of it, or that you have none; then the rules that style
  its values searched. It says the values below were checked from the code only.
- A second line that names neither a member opened nor that lookup is not
  filled: do step 6 first.
- If the members write no value in classes, the second line says so.
- A line's own count is over that position in the members — *4 of 4* pages, or
  *8 of 8* fields where each page has two. **A line whose region has a family of
  its own carries that count instead** — `ui-consistency:conventions`,
  *A family that differs by region*.

An example, filled in:

````markdown
returns against list page (all five render a toolbar and a table of rows, and
src/pages keeps them together) — from orders, 4 members of 5 candidates in the
app, read 2026-09-17
rendered: orders opened, with its filter pane open, in light and dark — none

- [ ] page holder — the shared page holder, as its own landmark — 4 of 4, 4 files
- [ ] toolbar in the header, title one level down — 4 of 4, 4 files
- [ ] rows — the shared table, row height on the base — 4 of 4, 4 files
      (the three above: the holder's, the toolbar's and the table's exact names,
      over the 4 members' page files)
- [ ] open row — marked the way shipments marks it (the mechanism), as asked,
      src/pages/shipments/page, where a row is marked open; with the theme's
      pale tint, #eef4ff, the other 3 use (the values), the majority, 3 of 4
- [ ] while a filter applies — the shared toggle shows *on* and the rows narrow;
      reached by choosing a status; kept in the address, so a reload keeps it —
      10 of 14
- [ ] form — validated through the shared helper, not its own — the shared piece,
      against the copy in shipments
- [ ] field — label tied to it, error under it, through the shared field — 8 of 8
- [ ] submit — the shared button, full-width, in the content area — the majority,
      3 of 4 across 4 files
- [ ] request failure — the shared error helper, not a new message box — 3 of 4
- [ ] toolbar to rows — a gap of the theme's medium spacing, 16; 2 of the 4
      write the number by hand — the majority, 4 of 4, 4 files
- [ ] search field — 260 wide, no theme entry — the majority, 3 of 4, 3 files
- [ ] every other colour and spacing through the theme, on its base of 4; no
      literal — the majority, 4 of 4, 4 files
- [ ] not copied from orders: its title text, a margin none of the other 3
      has, and its own error box — the project has a shared error helper
- [ ] left out: the export action the 4 members have — the person: *returns
      are not exported*
````

## Every item carries how, not whether

*Is the button there* gets ticked without looking. **The project's own piece, how
it is written, and what settled it** cannot be ticked without opening the page.

- **End each item with the report**: the level of the order that settled it and
  the numbers under it — *the majority, 3 of 4 across 4 files*, *the shared
  piece, against the copy in <page>*, *as asked*. Walking the checklist is then
  also reading every decision that was made (`ui-consistency:decisions`, *Say
  what settled it*).
- *As asked* covers only what the request itself says. How it is done carries
  its own level.
- **Each count carries its search**: the exact names, and the files it ran over,
  so a checker can count it again the same way. A search that served several
  lines is written once, under them.
- **Record each value by the theme's entry for that kind of value, with the
  value beside it** — *padded with the theme's medium spacing, 20*: the page is
  written from this line.
- If the reference or the members write that value by hand, record the entry all
  the same: what settled the value does not settle how it is written.
- If the theme that applies has no entry for a value, record the value and say
  so on the line — *260 wide, no theme entry*.
- **One source for each claim.** Where two precedents could settle a position,
  cite the one that did.
- **A line that rests on a reference names its file and the place in it**, so a
  checker reads the reference where the line does.
- If the work ports an older screen, that place is in the older screen's code,
  never in a document about it.
- **A cited precedent says which half it is for** — the mechanism, or the values
  — where the two come from different places.
- **Name the behaviour** — *a click on the row, not on its checkbox or its
  actions, opens the detail*. Name an event or a prop only when that is what was
  counted.
- **A line that names a control says the state it shows**: *pointing down while
  the pane is open*.
- **Give each state the reference branches on that the user sees a line** —
  empty, loading, signed out, a flag, an expired session: what the user sees in
  it, how a check reaches it, and where it is kept and how long it lasts —
  *in the address, across a reload*; *nowhere, gone on leaving the page*.
- **A rule the work applies in several places** — *a menu of one action becomes
  a button* — says what counts — *one action the user can choose; a divider is
  not one* — and lists every place it applies, by file, inside the shared piece
  and outside it.
- **A role the design has, or the reference and the family have, that this page
  will not have goes on a *left out* line**, with who decided it, in their
  words. Never put one on *not copied*: that line is what only the reference
  has.
- A bare count names no level. After a shared piece — *the shared field — 8 of
  8* — it is level 4, with the piece's use among the members. After anything
  else it is the majority, level 6. Name every other level.
- **If the family is split on whether the role is there at all**, the line
  carries both decisions: *present — the majority, 6 of 8; through the shared
  date picker — the shared piece* (`ui-consistency:conventions`, *Counting
  honestly*).
- **If the family has no convention at a position**, say that on the line
  instead of a number that reads as one: *no convention — three ways across 8
  files; the two newest write it this way* (`ui-consistency:conventions`, *When
  a count is not a convention at all*).

## Which positions get a line

- Give a line to every position that carries something: a piece the project
  shares, a convention with a count behind it, and what must not be copied.
- **Give a line to every position the task changes, and to every one you counted
  and found split**: with no convention, the line says so.
- Give none to what the technology gives for free, and say out loud that such a
  position was omitted.
- Keep every state line and every *left out* line. One state line can carry
  states that show the same thing.

## A snapshot, and the code wins

- The first line says when it was read.
- If the checklist and the code disagree, the code is right — the project's
  pages and shared code as they stand, never the change under check. Work
  the checklist out again from them; never argue with the copy in hand.
- **If a person changes a line, rewrite it in place**, ending with what settled
  it — their words. Never keep the old line beside the new one.
- If a line is put off, mark it `parked — waiting on <what>`: it is not asked of
  the page until it is moved back.
- That first line and the short body make it **the extract a task carries out of
  the repository**. What a task takes with it, and who decides that it goes, is
  `../planning/plan-file.md`.
