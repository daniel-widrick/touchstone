# House rules

Decisions made while reviewing what the skill produced on real pages. They
are judgment, not evidence. Rules that rest on them cite `house:<date> <words>`
and carry the support level `house-preference` unless research was found to
back them, in which case the research is cited first and the house decision
is kept for the part the research does not cover.

## 2026-11-16 depiction over words

Reviewing a rebuilt daily-briefing page, where the forecast's weather symbols
had been replaced by a table of row labels.

- When a clear, concise image is universally understood, prefer it to text: a
  raindrop for rain, a cloud for cloud cover.
- Leave a label off when the value already says what it is: "45 degrees" needs
  no "Temp" beside it. Keep a label where no clear picture exists, such as
  wind speed in mph.
- Reason: language models are good at producing words and reach for them where
  a clearer depiction exists. The same conclusion was reached independently in
  earlier game-interface work.

A later intake (`symbols.md`) found research support for the first point,
within limits, and none for the second. Rules: COPY-016 (symbols, some research
support) and COPY-017 (leaving labels off, house preference).

## 2026-11-16 show what fits plus More, no side scrolling

Reviewing the same product's header at tablet widths, where the tab row
scrolled sideways with several tabs cut off.

- A row of navigation or controls that does not fit shows as many items as fit
  and puts the rest behind a labeled More button.
- A row that scrolls sideways is not an acceptable control.
- Reason: hidden items behind a sideways scroll are not discoverable, and no
  source supports the pattern.

Rule: NAV-014. The combination of visible links plus a menu is backed by
published research for phones; ruling out the sideways scroll rests on this
decision.

## 2026-11-17 saving model per panel, shown by the controls

Reviewing an audit of a settings screen whose tabs save differently
(assignments at once, text forms behind Save), after pushback from a UX
engineer on the team.

- Mixing models across tabs or panels is fine; the published sources already
  say so, and the rule's wording ("a screen") had let an audit read the whole
  product as one form.
- Each panel should make its model plain through its controls: a "Saved"
  beside each instant change, or a Save button that enables only when
  something has changed.
- A written note per tab explaining how it saves is a fallback, not the fix,
  because it is the interface explaining itself.

Rule: FORM-016, reworded so the unit is the form or panel.

## 2026-11-17 compact filters, scope declarations, conventions against major rules

From feedback after audits of two production products.

- A compact filter control above the list or table it filters may go without
  a visible label when it has an accessible name and its shown value names
  what it filters ("All statuses"). A bare "All" still fails. Reason: the
  label rule exists so people remember what a field is for and can review
  what they entered; a filter that shows its dimension at all times does
  both. Rule: FORM-002, exception.
- A product may declare itself desktop-only or a dense operational tool in
  its project instructions. Desktop-only lifts the phone-width rules but not
  reflow at 400 percent zoom, which desktop users also meet. Dense allows 14px
  running text, the size compact type sets for productive interfaces use.
  Rules: RESP-001, RESP-003, RESP-004, RESP-005, VIS-001.
- A house convention outranks a minor rule and never a blocker. Against a
  major rule it does not win, but the failure is reported once as a finding
  about the convention, because the fix belongs to the convention across the
  product.

## 2026-12-03 working-tool feedback on a visual builder

From the owner's first hands-on session with a visual SQL query builder in a
desktop database tool, after it had passed tests and review.

- Results and other output regions start collapsed until there is output,
  and secondary panels (the clause side panel, the results) can be folded
  away. Rule: DATA-018.
- A table box on the canvas lists its columns up to a limit with a "more"
  control, and each column can be ticked in or out of the output there.
  Rules: DATA-017, ACT-015.
- Clicking a join on the canvas should go to that join's settings; the
  canvas depicting it and doing nothing was a dead end. Rule: ACT-015.
- A condition's right side must take a column or typed text in one control,
  and grouping and sorting must take expressions as well as columns. Rule:
  FORM-021.
- Long pick lists should be typed into with loose matching below the field.
  Rule: FORM-020.
- Having to press "Add" after filling in a filter was clunky; a complete
  condition should apply and the SQL update at once. Rule: FORM-022.
- Every button needs hover text saying what it is or does, in five words at
  most. The limit matters as much as the presence. Rule: ACT-014.
- "SQL condition" was not understood: a label named after the mechanism.
  Existing rules COPY-007 and COPY-009 already cover it.
- The visual and SQL views should be collapsible sections, which then are
  the mode choice, in place of a toggle plus a collapsible SQL pane. Rule:
  DATA-019.
- Long hint text in a small box in the corner was hard to read. Rule:
  VIS-021.
- Reason, common to all: the builder was correct but made the user go to the
  controls instead of acting on what was in front of them, and asked for
  steps that added nothing.

## 2026-12-04 second session with a visual builder

From the owner's second hands-on session with the same visual SQL query
builder.

- Tables listed in the schema tree beside the canvas should drag onto it;
  finding them again in a picker repeated work. Rule: ACT-016.
- Adding conditions gave only a flat AND list; real filters need AND and OR
  groups, nested, with brackets. Rule: FORM-023.
- Joins, columns, filters and the rest as one long scrolling pane was bad;
  split them so one part shows at a time. Rule: DATA-020.
