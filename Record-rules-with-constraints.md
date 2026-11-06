Some facts about your software are rules rather than values: an order's number is always above
zero, and an order that is paid has a total above zero. On this page you write two such rules into
the *Commerce* model, so that everyone who reads the model sees them. Use it for any rule that the
cards and lines alone can't say.

A rule like this is a *constraint*. You write it in any language you like: OCL (a formal language
for rules about a UML model), plain English, or another.

**Archforge records a rule, and never evaluates it.** It keeps the text exactly as you typed it,
and the elements the rule is about. It never reads the text for meaning, so it never tells you when
the model, or the data your software holds, breaks the rule, even though the rule shows on the
diagram. Checking the rule is up to you, your code or your tests.

You need the *Commerce* model from [[Grow your class model]]. If a word is new to you, look it up
in [[Glossary and common questions]].

## 1. A short rule about one class

1. Open the *Commerce* diagram, and select *Order*.
2. In **Properties**, choose **+** beside **Constraints · 0**. The editor opens, with *Order*
   under **Constrained elements**, and *Constraint 1* in **Name**.
3. Replace *Constraint 1* in **Name** with *positiveNumber*.
4. In **Expression**, type `number > 0`.
5. In **Language**, pick **OCL**. (You can also type any other language there. Left empty, the
   rule is plain text.)
6. Choose the check at the editor's foot.

The rule shows in braces under *Order*'s card: `{number > 0}`.

## 2. A longer rule about two elements

This rule is about orders and their status, so it names both *Order* and *OrderStatus*.

1. With *Order* still selected, choose **+** beside **Constraints · 1**.
2. Replace the name in **Name** with *paidInFull*.
3. In **Language**, pick **OCL**.
4. In **Expression**, type `status = OrderStatus::Paid`.
5. Press Enter for a new line. (In this field, Enter does not apply the editor.)
6. Type `implies total.amount > 0`.
7. Under **Constrained elements**, choose the **+** after *Order*, and pick *OrderStatus*.
8. Under **On this diagram**, check that **Linked note** is chosen. Archforge chooses it for a
   long rule about several elements.
9. Choose the check at the editor's foot.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-constraints-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-constraints-light.png" alt="Order selected: {number > 0} in braces under its card, and the note paidInFull, marked CONSTRAINT · NOT EVALUATED, joined by dashed lines to Order and OrderStatus; Properties shows Constraints · 2 with the editor open on paidInFull, its language OCL, its expression on two lines, and Linked note chosen." width="100%">
</picture>

*A short rule in braces under Order, and a longer one in a linked note. Both are part of the
model, and neither is evaluated.*

The note says *CONSTRAINT · NOT EVALUATED*, and dashed lines join it to *Order* and *OrderStatus*.
It looks different from a plain note on purpose: a plain note is your remark on one diagram, while
a constraint is part of the model.

## What Archforge checks, and what it doesn't

- **It refuses a rule with no expression.** The editor says *Type an expression. A constraint
  without one states no rule.*
- **A rule names only elements of this model.** When you delete one of them, the rule drops it in
  the same step, and a message says what the rule is about now. A rule left naming nothing is
  deleted with it. ⌘Z (Ctrl Z) brings both back.
- **It never checks the rule itself.** It doesn't read the expression, and it doesn't test the
  model or your data against it. The editor says so too: *Stored as written. Archforge keeps the
  text and its references but does not evaluate it: nothing is checked against the model.*

## Change a rule later

- **To edit it**, choose its pencil under **Constraints** in **Properties**, or double-click its
  braces or its note on the diagram.
- **To show it differently on this diagram**, choose **Braces** or **Linked note** under
  **On this diagram**. Each diagram makes its own choice; the rule itself is shared.
- **To take it off this diagram only**, select its braces or note and press Delete. The rule stays
  in the model.
- **To delete it from the model**, choose the bin in its editor.

More in the manual:
[State a rule: constraints](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#12-state-a-rule-constraints),
and the rules in
[Constraints](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#constraints).

## Next

- Label elements with your team's own words, such as "stored in a table":
  **[[Your own modelling conventions]]**.
- Everything new in this version: **[[What's new in 0.13.0|New-in-0.13.0]]**.
