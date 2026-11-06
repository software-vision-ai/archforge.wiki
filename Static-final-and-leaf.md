Three small settings, each one tick box, say how a class or a member may be used. In version 0.13.0
the card shows each of them:

| Setting | Says | On the card |
|---|---|---|
| **Static** | A member belongs to the class as a whole, not to each instance. | The row is underlined. |
| **No subclasses (final)** | Nothing may be a more specific kind of this class. | `{final}` after the class's name. |
| **No redefinition (leaf)** | A more specific class may not replace this member. | `{leaf}` after the member. |

*Final* and *leaf* are both restrictions, but on different things. Final stops new *kinds* below a
class. Leaf stops a more specific class from *replacing a member* it inherits. A class can be
final and its members not leaf, or the other way round.

The first example uses the *Commerce* model from [[Grow your class model]]. The other two use the
*Payments* diagram from [Group the kinds of a class](Group-kinds-and-nest-types#group-the-kinds-of-a-class).
If a word is new to you, look it up in [[Glossary and common questions]].

Keys are written for macOS first, then for Windows and Linux in brackets: ⇧⌘↩ (Ctrl Shift Enter)
means Shift, Command and Return on a Mac, and Control, Shift and Enter elsewhere.

## Static: a member of the class as a whole

Most facts and actions belong to each instance: every order has its own number. Some belong to the
class as a whole. Handing out the next free order number is one counter for all orders, not one per
order. UML calls such a member *static*.

1. Open the *Commerce* diagram, and select *Order*.
2. Press ⇧⌘↩ (Ctrl Shift Enter). A draft row opens in the operations compartment.
3. Type *nextNumber*, press Tab, type *Integer*, and press Enter.
4. Press Escape to close the empty draft row.
5. In **Properties**, under **Operations**, choose the pencil on *nextNumber*. Its editor opens.
6. Tick **Static**.
7. Choose the check at the editor's foot.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-static-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-static-light.png" alt="Order selected; its operation nextNumber() : Integer is underlined on its card, and the operation editor in Properties has Static ticked." width="100%">
</picture>

*An underlined row is a static member: it belongs to Order itself, not to each order. (The braces
under Order come from [[Record rules with constraints]].)*

The row `+ nextNumber() : Integer` is now underlined, on every card that shows *Order*, and in
**Properties**. An attribute works the same way: tick **Static** in its editor for a value that all
instances share. To undo it, open the editor again and clear **Static**.

More in the manual:
[A member of the class as a whole: static members](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#a-member-of-the-class-as-a-whole-static-members).

## Final: no more specific kinds

Card payments are handled one way, by one payment provider, and nobody should make a special kind of
card payment that might behave differently. Marking *CardPayment* as *final* says that nothing may
be a more specific kind of it.

1. Open the *Payments* diagram, and select *CardPayment*.
2. In **Properties**, tick **No subclasses (final)**.

Its card now shows `{final}` after its name, on every diagram. *CardPayment* is still a kind of
*Payment*: final only stops new kinds *below* it.

- If you now draw a generalization from another class to *CardPayment*, nothing is drawn, and the
  top of the canvas says why.
- You can only tick the box while nothing is a more specific kind of the class yet. Otherwise the
  box stays clear, and **Properties** names those classes, with a button such as
  **Select the generalization** to find their lines.
- Clear the box to allow more specific kinds again.

More in the manual:
[Allow no more specific kinds: final](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#allow-no-more-specific-kinds-final).

## Leaf: no replaced members

A more specific class may *redefine* a member it inherits: *CardPayment* could replace *Payment*'s
*amount* with an amount of its own. Sometimes the general class must keep control, so that every
payment's amount means the same. A *leaf* member may be inherited, but not replaced. Other classes
may still be kinds of *Payment*.

1. On the *Payments* diagram, select *Payment*.
2. In **Properties**, under **Attributes**, choose the pencil on *amount*. Its editor opens.
3. Tick **No redefinition (leaf)**.
4. Choose the check at the editor's foot.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-final-leaf-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-final-leaf-light.png" alt="The diagram Payments: CardPayment with {final} after its name, and Payment's row amount : Money {leaf}; Payment selected with the attribute editor open on amount, No redefinition (leaf) ticked." width="100%">
</picture>

*`{final}` after a class's name: no more specific kinds. `{leaf}` after a member: no replacing it.*

*Payment*'s row now reads `+ amount : Money {leaf}`. If a more specific class gets an attribute
whose **Redefines** names *amount*, choosing *amount* there is refused, and the reason shows under
the field.

An operation has the same box in its editor. A class, an interface, an enumeration, a data type and
a primitive type have it too, in their **Properties**, right after **No subclasses (final)**. The
card then shows `{leaf}` after the name, or `{final, leaf}` with both ticked. As with final, you can
only tick it while nothing redefines the element yet.

More in the manual:
[Allow no replaced members: leaf](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#allow-no-replaced-members-leaf).

## Next

- The exact messages when a final class or a leaf member refuses a change:
  [When Archforge refuses a change](Glossary-and-common-questions#when-archforge-refuses-a-change).
- Make one class work for many types: **[[Reuse a class with a template]]**.
- Everything new in this version: **[[What's new in 0.13.0|New-in-0.13.0]]**.
