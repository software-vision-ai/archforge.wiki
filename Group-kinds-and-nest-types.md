As a model grows, it helps to say how its classes fit together. This page shows two ways, both
new in version 0.13.0:

- **[Group the kinds of a class](#group-the-kinds-of-a-class)**: every payment is made by card,
  by bank transfer or from a wallet, and never two at once. Use it when a class comes in a few
  more specific kinds, and you want to say whether they cover every case and whether they overlap.
- **[Keep a type inside its class](#keep-a-type-inside-its-class)**: an order's status only makes
  sense for orders. Use it when a type belongs to the one class that uses it.

You need the *Commerce* model from [[Grow your class model]]. If a word is new to you, look it up
in [[Glossary and common questions]].

Keys are written for macOS first, then for Windows and Linux in brackets: ⌘↩ (Ctrl Enter) means
Command and Return on a Mac, and Control and Enter elsewhere.

## Group the kinds of a class

A *generalization* is a line that says one class is a more specific kind of another: a card
payment is a kind of payment. On its own, it doesn't say whether the kinds cover every payment, or
whether one payment can be two kinds at once. A *generalization set* groups the generalizations
to one class, and says both.

You draw it on a new diagram for payments. The [[Static, final and leaf|Static-final-and-leaf]]
page builds on it too.

**Make the classes**

1. Choose the **+** at the start of the row of tabs in the middle of the window. The
   **New diagram** dialog opens.
2. Choose the **UML structure diagram** card, then **Continue**. Keep the **Class diagram** card,
   and choose **Continue** again.
3. In **Name**, type *Payments*.
4. Choose **Create**.
5. Choose the classifier tool (its tooltip says **Class**), and click near the top of the canvas.
6. Type *Payment* and press Enter.
7. With *Payment* selected, press ⌘↩ (Ctrl Enter).
8. Type *amount*, press Tab, type *Money*, and press Enter.
9. Press Escape.
10. Choose the classifier tool and click below *Payment*, towards the left.
11. Type *CardPayment* and press Enter.
12. In the same way, add *BankTransfer* and *WalletPayment* beside it, in a row.

**Draw the generalizations**

1. Open the chevron beside the **Relationship** tool and choose **Generalization**.
2. Press on *CardPayment*, drag onto *Payment*, and let go. A line with a hollow triangle at
   *Payment* says that a card payment is a kind of payment.
3. Choose the **Relationship** tool again. It still draws generalizations.
4. Drag from *BankTransfer* onto *Payment*.
5. Choose the **Relationship** tool again, and drag from *WalletPayment* onto *Payment*.

**Group them in a set**

There is no tool for a set: you select its generalizations and group them.

1. Click *CardPayment*'s line to select it.
2. Hold Shift, and click the other two lines. All three are selected.
3. Right-click one of them and choose **Create generalization set…** (⌥⌘G, or Ctrl Alt G).
   **Properties** shows the new set, named *GeneralizationSet 1*, with its **Name** field active.
4. Select the whole name with ⌘A (Ctrl A), type *method*, and press Enter.
5. Under **Completeness**, choose **Complete**.
6. Under **Disjointness**, choose **Disjoint**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-generalization-set-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-generalization-set-light.png" alt="The diagram Payments: CardPayment, BankTransfer and WalletPayment below Payment, their generalizations crossed by a dashed line labelled method {complete, disjoint}; Properties shows the set with Complete and Disjoint chosen and its three members." width="100%">
</picture>

*The dashed line across the three generalizations is the set. Its label says every payment is
exactly one of these kinds.*

The two choices mean:

| Choice | Means | For payments |
|---|---|---|
| **Complete** | Every instance is one of these kinds. | There is no plain payment. |
| **Incomplete** | There may be other kinds too. | A voucher payment might come later. |
| **Disjoint** | No instance is two kinds at once. | A payment is made one way only. |
| **Overlapping** | One instance may be several kinds. | One payment could be part card, part wallet. |

A new set starts **Incomplete** and **Overlapping**, and its label says so until you choose
otherwise. To select the set again, click its label, or its row in **Models**.

- **To add or take out a member**, use **Members** in the set's **Properties**: its **+** offers
  the other generalizations to *Payment*, and the cross takes one out. Or right-click selected
  generalizations and choose **Add to set ▸ method**.
- **To move the label**, drag it. Each diagram keeps its own place for it.
- **To remove the grouping**, select the set and press Delete. The generalizations stay.

More in the manual:
[Divide a class into kinds: generalization sets](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#divide-a-class-into-kinds-generalization-sets),
and the rules in
[Generalization sets](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#generalization-sets).

## Keep a type inside its class

*OrderStatus* only makes sense for orders. Keeping it inside *Order* says so, and keeps it apart
from a status that another class might have one day. A type that a class owns, rather than a
package, is *nested* in that class. UML calls it a *nested classifier*.

1. Open the *Commerce* diagram.
2. Select *OrderStatus*.
3. In **Properties**, open **Owner**. It shows the root package, which has your project's name.
4. Choose *Order*.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-nested-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-nested-light.png" alt="OrderStatus selected below Order, joined to it by a line ending in a circled plus at Order; Models lists OrderStatus under Order with nested after its name; Properties shows Owner Order." width="100%">
</picture>

*The line ending in ⊕ at Order says that Order owns OrderStatus. (The rules beside Order come
from [[Record rules with constraints]].)*

**Models** now lists *OrderStatus* under *Order*, with a muted *nested* after its name. On the
diagram, a line ending in ⊕ at *Order* shows who owns it. Archforge draws that line while both
cards are on the diagram, and you can't select it. On a diagram without *Order*, the card reads
*Order::OrderStatus*, so you can still tell where it belongs.

Nothing else changes: *Order*'s *status* is still an *OrderStatus*, with the same literals.

- **To make a new type inside a class**, right-click the class in **Models**, choose
  **New inside Order ▸**, and pick a kind. Or choose **+** beside **Nested classifiers** in the
  class's **Properties**. Then drag the new row onto a diagram to show it there.
- **To move it out again**, pick a package as its **Owner**.
- **Who can own a type**: a class, an interface or an association class. An enumeration, a data
  type or a primitive type owns none, and a primitive type or an association class always stays
  in a package. The **Owner** menu lists what can't take it as disabled, with the reason.

Placing one card over another on a diagram changes nothing in the model. Only **Owner** and
**Models** change who owns a type.

More in the manual:
[Keep a type inside its class: nested classifiers](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#keep-a-type-inside-its-class-nested-classifiers),
and the rules in
[Nested classifiers](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#nested-classifiers).

## Next

- Say that nothing may be a more specific kind of *CardPayment*, or replace *Payment*'s *amount*:
  **[[Static, final and leaf|Static-final-and-leaf]]**.
- Something refused? See
  [When Archforge refuses a change](Glossary-and-common-questions#when-archforge-refuses-a-change).
- Everything new in this version: **[[What's new in 0.13.0|New-in-0.13.0]]**.
