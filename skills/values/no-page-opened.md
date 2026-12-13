# No page can be opened

**Read when:** no page of the family can be opened in a browser, and a value the
pages write is about to be recorded or checked.

**Search every rule that styles a value the pages write, once for the whole
family, for one that overrides it**:

- the stylesheets its pages load: search each class as plain text, without its
  dot, so that an attribute selector matching part of a class list is found as
  well as the class as a selector;
- the theme's own rules and defaults for the component at the position, and for
  its neighbour where the value is a gap between them;
- the shared piece's own rules;
- each in every state the page renders — disabled, busy, selected, open — not
  only at rest;
- if the rules of the classes the pages write sit in a cascade layer, read the
  selector of every rule outside every layer, and keep each that reaches an
  element the family writes;
- decide which rule wins by the cascade: layers decide before specificity, and
  a rule outside every layer beats a layered one unless the layered one is
  marked important.

Then:

- If such a rule wins at a position, record there both the value written and
  the value it renders, and report the rule with the positions it reaches.
- If it wins where a piece stands at one position and not at another, record
  both positions: one piece rendering two ways is a finding.
- If neither the rendered page nor the code can tell, name that value
  unevaluated.
