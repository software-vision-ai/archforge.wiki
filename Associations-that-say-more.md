An association says that two classes are linked: a customer *places* orders. This page shows two
ways to make a link say more, both new in version 0.13.0:

- **[Find an item by a key](#find-an-item-by-a-key)**: a customer and an order number pick out
  one order. Use it when your software looks things up by a value, such as a number, a code or a
  name.
- **[Link three classes at once](#link-three-classes-at-once)**: a customer is recommended a
  product from a catalogue. Use it when a link only makes sense with all three.

Each part takes a few minutes. You need the *Commerce* model from [[Grow your class model]], with
the association *places* from [[Your first class diagram]]. If a word is new to you, look it up
in [[Glossary and common questions]].

Keys are written for macOS first, then for Windows and Linux in brackets: ⌘↩ (Ctrl Enter) means
Command and Return on a Mac, and Control and Enter elsewhere.

## Find an item by a key

A customer places many orders, and your software often looks one of them up by its number: "this
customer's order 7". A customer and a number together pick out at most one order. The value that
does the picking is a *qualifier*, and an association with one is a *qualified association*.

The qualifier goes on the end of the class that does the looking up. A customer looks up its
orders, so it goes on the end at *Customer*.

1. Open the *Commerce* diagram.
2. Click the line *places* to select it. **Properties** shows a section for each end.
3. Below the fields of **End at Customer**, find **Qualifiers · 0**, and choose its **+**. The
   qualifier's editor opens.
4. In **Name**, type *number*.
5. Open **Type** and choose *Integer*.
6. Leave **Multiplicity** empty. Empty means one: one number picks.
7. Choose the check at the editor's foot.
8. Under **End at Order**, the field that said **Multiplicity** now says **Per qualifier value**.
   Open it and choose `0..1`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-qualifier-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-qualifier-light.png" alt="The association places selected: a small box reading number : Integer against Customer's card, and 0..1 at Order's end; Properties shows End at Customer with Qualifiers · 1 and the qualifier's editor open on number." width="100%">
</picture>

*The box against Customer holds the qualifier. Read the line as: one customer and one number pick
0..1 orders. (The rules beside Order come from [[Record rules with constraints]].)*

A small box reading `number : Integer` now sits against *Customer*'s card, where the line starts.
The `0..1` at *Order* counts the orders for one number, not all of a customer's orders. Choose the
pencil on *number* to see it said in words: *One Customer and one number pick 0..1 orders.*

A qualifier is not an attribute: *Customer*'s card and its **Attributes** don't list it.

- **To change it**, choose the pencil on its row under **Qualifiers**, or double-click the row.
- **To remove it**, choose the red bin in its editor.
- **To pick by more than one value**, such as a year and a number, add another qualifier with
  **+**. The arrows in the editor change their order.

More in the manual:
[Find an item by a key: qualified associations](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#find-an-item-by-a-key-qualified-associations),
and the rules in
[Qualified associations](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#qualified-associations).

## Link three classes at once

The shop recommends products to customers, and each recommendation comes from a catalogue, such
as the summer catalogue. Lines between pairs of classes can't say which catalogue recommended which
product to whom. An association that joins three or more classes at once is an
*n-ary association*. It is drawn as a diamond, with a leg to each class.

You draw it on a new diagram, so the legs have room.

**Make the diagram and its classes**

1. Choose the **+** at the start of the row of tabs in the middle of the window. The
   **New diagram** dialog opens.
2. Choose the **UML structure diagram** card, then **Continue**. Keep the **Class diagram** card,
   and choose **Continue** again.
3. In **Name**, type *Recommendations*.
4. Choose **Create**.
5. Drag *Customer*'s row from **Models** onto the canvas, towards the top left.
6. Drag *Product*'s row onto the canvas, towards the top right.
7. Choose the classifier tool. Its tooltip says **Class**.
8. Click on the canvas below the two cards.
9. Type *Catalog* and press Enter. (The class keeps this short name, as in the picture.)

**Draw the association**

You draw an n-ary association by clicking each class in turn, not by dragging.

1. Open the chevron beside the **Relationship** tool.
2. Choose **N-ary association**, below the second divider.
3. Click *Customer*.
4. Click *Product*. A diamond appears between them, and the bar at the top of the canvas counts
   the ends.
5. Click *Catalog*.
6. Press Enter. The association is drawn and selected.
7. In **Properties**, type *recommends* in **Name** and press Enter.
8. Under **Ends · 3**, choose the pencil on the *catalog* row. The end's editor opens.
9. Open **Multiplicity** and choose `1`.
10. Choose the check at the editor's foot.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-nary-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-nary-light.png" alt="The diagram Recommendations: a diamond named recommends with legs to Customer, Product and Catalog, and 1 at Catalog; Properties shows Ends · 3 with the editor open on the catalog end." width="100%">
</picture>

*One association with three legs. For one customer and one product, there is exactly one
catalogue.*

Each end is named after its class (*customer*, *product*, *catalog*) and starts at `*`, any number.
An end's multiplicity counts the instances at that end for one choice at every other end. A click
on the diamond, or on any leg, selects the whole association.

- **To add an end**, choose **+** beside **Ends**, then click a class.
- **To move an end** to another class, drag the end of its leg onto that class.
- **To remove an end**, choose the red bin in the end's editor. With three ends left, Archforge
  asks first: **Keep 3 ends** changes nothing, and **Make it binary** turns it into an ordinary
  association between the two classes left.

If you press Escape, choose another tool, or click empty canvas while drawing, nothing is added.
An n-ary association joins classes and interfaces only.

Two things an ordinary association has are not offered on an n-ary association's ends: they are
never aggregations, so the end's editor has no **Aggregation**, and they have no **Stereotypes**
section in **Properties** yet.

More in the manual:
[Link three things at once: n-ary associations](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#link-three-things-at-once-n-ary-associations),
and the rules in
[N-ary associations](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#n-ary-associations).

## Next

- Group the kinds of a class, and keep a type inside its class: **[[Group kinds and nest types]]**.
- Something refused? See
  [When Archforge refuses a change](Glossary-and-common-questions#when-archforge-refuses-a-change).
- Everything new in this version: **[[What's new in 0.13.0|New-in-0.13.0]]**.
