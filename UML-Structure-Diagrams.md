On this page you build a shop in three packages: *Sales* for selling, *Shared* for what every area
of the shop shares, and *Operations* for getting orders to customers. You show them on one UML
structure diagram, choose which diagram a package opens, and delete a diagram and a package. Then
you join the packages with a dependency, an import and a merge, and look at all that a package
holds in the end. Each section starts where the one before ends.

The manual builds the same shop, with every message and option, in
[Walk through a shop in packages](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#walk-through-a-shop-in-packages),
part of its chapter
[UML structure diagrams](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md).
If a word is new to you, look it up in [[Glossary and common questions]].

Keys are written for macOS first, then for Windows and Linux in brackets. ⌘ is the Command key
and ⇧ is the Shift key; ↩ is Return (Enter), and ↓ and ↑ are the arrow keys. So ⌘↓ (Ctrl ↓)
means Command and the Down arrow on a Mac, and Control and the Down arrow elsewhere.

## Before you start

The shop has a project of its own, so the shop from [[Grow your class model]] stays as it is.

1. Start a project as in [Create a project](Getting-started#4-create-a-project), and name it
   *Commerce platform*.
2. If the folder already holds a project of that name, choose **Change…** and pick another folder.
3. Choose **Create project**.

Archforge doesn't convert older UML models. A project that holds UML class diagrams of the kind an
earlier version stored doesn't open, so build such a model again in a new project.

## 1. Build the shop's packages

1. Choose the **+** at the start of the row of tabs, then the **UML structure diagram** card and
   **Continue**. Keep the **Class diagram** card, and choose **Continue** again.
2. In **Name**, type *Commerce platform*. Leave **Package** as it is, and choose **Create**. The
   diagram's package is the *root package*, which has the project's name.
3. Choose the **Package** tool (the folder) in the toolbar, and click near the top left of the
   canvas. Type *Sales* and press Enter.
4. Make *Shared* to the right of *Sales*, and *Operations* to the right of *Shared*, the same way.
5. Select each card, and drag the handle at its lower right corner down and to the right, until
   the card is about half as tall again.

Each package comes with a UML structure diagram of its own, named like it. That is the package's
*default diagram*, which its card shows in small, labelled *Diagram preview*.

Now fill the packages as the table says, *Shared* first, so that *Money* is there to use as a
type. To go into a package, select it and choose **Open** on its card, or press ⌘↓ (Ctrl ↓). The
classifier tool there makes classifiers in that package. Make them as in
[[Your first class diagram]], and *Money* as in
[An order's total: a data type](Grow-your-class-model#4-an-orders-total-a-data-type).

| Package | What it holds |
|---|---|
| *Shared* | The data type *Money* with `amount : Real` and `currency : String`, and the class *CurrencyConverter* with the operation `convert() : Money` |
| *Sales* | The classes *Customer* with `name : String` and *Order* with `number : Integer` and `total : Money`, the association *places* from *Customer* to *Order* with its ends as in [Set its ends](Your-first-class-diagram#5-set-its-ends), and the package *Payments*, made with the **Package** tool on *Sales*'s diagram |
| *Payments* | The class *Payment* with `amount : Money` |
| *Operations* | The classes *Shipment* with `trackingCode : String` and *Warehouse* with `name : String` |

Then choose *Commerce platform* in the path bar at the canvas's top left to come back to the root's
diagram.

## 2. Show packages and classes from any branch

A UML structure diagram can show packages and classes from anywhere in the model.

1. Drag *Payments*'s row from **Models** onto the canvas, under *Sales*, and make its card larger.
2. Drag *Order*'s row to the right of *Payments*, and *Customer*'s to the right of *Order*.

Showing an element on a diagram never moves it, so all three stay in *Sales*. The association
*places* joins *Order* and *Customer* by itself. Under each package's card, *Owner:* names the
packages that hold it. *Order* and *Customer* are dimmed, with *CLASS · SALES* above their names,
as they belong to *Sales*, not to the package of this diagram.

## 3. Arrange a card or move an element

Dragging a card arranges the diagram. Only an explicit move puts an element into another package.

1. Drag *Customer*'s card onto *Shared*'s card, and let go where it lies wholly inside *Shared*'s
   preview.

*Shared*'s preview makes way while *Customer* is there, but nothing in the model changed.
*Customer*'s card still says *CLASS · SALES*.

2. Select *Customer*. In **Properties**, open **Owner**. It lists every package by its path, with
   *Commerce platform › Sales* ticked. Those that can't hold *Customer* come last, disabled, each
   with the reason.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-structure-owner-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-structure-owner-light.png" alt="Customer's card let go inside Shared's card, which shows Shared's name at its top left instead of its preview; Customer, still in Sales, is selected, and its Owner menu is open in Properties: every package by its path, Commerce platform › Sales ticked and Commerce platform › Shared highlighted, then the classes, and last, disabled, Customer itself and the data type Money, which owns none." width="100%">
</picture>

*Dragging the card moved nothing in the model. The Owner menu moves Customer.*

3. Choose *Commerce platform › Shared*. **Models** lists *Customer* under *Shared*, and its card
   says *CLASS · SHARED*. The move is one step that you can undo.

*Shared*'s preview still doesn't show *Customer*. A preview is a picture of the package's default
diagram, not a list of what the package holds.

4. Drag *Customer*'s card back to the right of *Order*.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-structure-overview-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-structure-overview-light.png" alt="The root's diagram Commerce platform: Sales, Shared and Operations in a row, each card with its Diagram preview and Owner: Commerce platform under it; under them Payments, with Owner: Commerce platform › Sales, then Order and Customer, dimmed, joined by their line with orders and * at Order and 1 at Customer, Customer's card saying CLASS · SHARED; Models lists Customer under Shared." width="100%">
</picture>

*The overview: three packages, Payments from inside Sales, and two classes from other packages,
dimmed.*

## 4. Choose which diagram a package opens

*Sales*'s card shows its default diagram, *Sales*, with *Customer*, *Order* and *Payments*. To show
only *Order* and *Payments* there, give *Sales* a second diagram and make it the default.

1. Choose the **+** at the start of the row of tabs, then the **UML structure diagram** card and
   **Continue**. Keep the **Class diagram** card, and choose **Continue** again.
2. In **Name**, type *Sales overview*. In **Package**, choose *Sales*. Choose **Create**.
3. Drag *Order*'s row from **Models** onto the new diagram, then *Payments*'s row to the right of
   *Order*.
4. Choose *Commerce platform* in the path bar. *Sales*'s card still shows *Sales*, as another
   diagram leaves a package's default as it was.
5. Select *Sales*'s card. In **Properties**, under **Parent package**, open **Default diagram** and
   choose *Sales overview*.

*Sales*'s card now shows *Sales overview* in small. The default is also the diagram that opens when
you go into the package.

6. With *Sales* still selected, choose **Open** on its card, or press ⌘↓ (Ctrl ↓). *Sales
   overview* opens.
7. Select *Payments*'s card and choose **Open**.

*Payments*'s diagram opens. Archforge remembers the way you went in: from *Commerce platform*,
through *Sales overview*, to *Payments*.

More in the manual:
[Choose a package's default diagram](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#choose-a-packages-default-diagram).

## 5. Delete a default diagram and come back

Archforge never deletes a package's default diagram alone. You choose the diagram that takes its
place, in the same step.

1. In the left rail, choose **Diagrams**. Right-click *Sales overview* and choose **Delete
   diagram**. The dialog says that *Sales overview* is the default diagram of *Sales*, and that
   *Sales* and its model elements stay.
2. Open **Replacement** and choose *Sales*. The dialog says *Sales becomes the default diagram of
   Sales. Sales overview will be deleted.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-default-replacement-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-default-replacement-light.png" alt="Inside Payments, the Delete diagram dialog for Sales overview open over Diagrams: This is the default diagram of Sales, Replacement set to Sales, and under it Sales becomes the default diagram of Sales. Sales overview will be deleted." width="100%">
</picture>

*A default diagram goes only with a replacement, chosen in the same dialog.*

3. Choose **Replace default and delete diagram**, the tick at the foot of the dialog.

*Sales overview* is deleted, and *Sales*'s card shows *Sales* again. *Order* and *Payments* stay in
the model, as deleting a diagram deletes none of the elements it shows. *Payments*'s diagram stays
open. **Undo**, in the message at the bottom of the canvas, brings *Sales overview* back.

4. Zoom out on *Payments*'s diagram until the zoom reaches 10 %, the least. Use a pinch, the
   scroll wheel with ⌘ (Ctrl), or the zoom buttons.

Zooming out to 10 % goes back the way you went in, passing over the deleted *Sales overview*.
*Commerce platform* opens, and a note under the path bar says *Sales overview was deleted.
Returned to Commerce platform.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-default-missing-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-default-missing-light.png" alt="The overview Commerce platform after zooming out of Payments, with the note Sales overview was deleted. Returned to Commerce platform. under the path bar; Sales's card shows Sales again, and Diagrams lists five UML structure diagrams, Sales overview gone." width="100%">
</picture>

*Back on the overview. The way back passed over the deleted diagram.*

The path bar, or ⌘↑ (Ctrl ↑), always opens a package's default diagram, whichever way you came.
More in the manual:
[Packages on a diagram, and the diagram inside each](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#packages-on-a-diagram-and-the-diagram-inside-each).

## 6. Take a card off a diagram or delete a package

On a diagram, Delete takes a card off, and the element stays in the model. **Delete from the
model…**, ⇧Delete (Shift+Delete), asks first, then deletes the element from the model and from
every diagram.

1. Select *Payments*'s card on the overview and press Delete. The card leaves this diagram only.
   *Payments* is still in **Models**, and *Sales*'s diagram still shows it.
2. Press ⌘Z (Ctrl Z) to bring the card back.
3. With *Payments*'s card still selected, press ⇧Delete (Shift+Delete). A package's card has no
   right-click menu, so on the canvas this key is how you delete a package from the model.

Archforge asks first, and says what will happen:

- *It disappears from 2 diagrams.* These are *Commerce platform* and *Sales*.
- *What it holds moves to Sales.* *Payment* goes up into *Sales*.
- *1 diagram moves to Sales.* *Payments*'s own diagram becomes one more diagram of *Sales*.

**Remove from this diagram only** does what Delete did, and **Cancel** changes nothing.

4. Choose **Delete**.

*Payments* leaves the model. The message at the bottom of the canvas says *Payments removed; what
it held moved to Sales · 1 diagram moved to Sales*. Moving what a package holds up before the
package goes is how Archforge deletes a package, not a rule of UML.

5. Choose **Undo** in the message, or press ⌘Z (Ctrl Z). *Payments* comes back with *Payment*, its
   diagram and its cards.

More in the manual:
[Removing and deleting](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#removing-and-deleting)
says what goes with each kind of element.

## 7. Draw a dependency between branches

An order's total is an amount of *Money*, which *Shared* holds. So when *Shared* changes, *Order*
may have to change too. UML calls this a *dependency*, from its *client*, *Order*, to its
*supplier*, *Shared*. A dependency can join a class and a package, wherever each of them lives.

1. On the overview, open the chevron beside the **Relationship** tool and choose **Dependency**.
2. Press on *Order*'s card, drag onto *Shared*'s card, and let go. A dashed line with an open
   arrow at *Shared* joins them, and **Properties** shows its **Client** and its **Supplier**.
3. In **Name**, type *Pricing lookup* and press Enter.
4. Choose the **Relationship** tool, which still draws a dependency. Drag from *Order*'s card onto
   *Shared*'s card once more.

Archforge makes no second dependency, and selects *Pricing lookup* again. One dependency in each
direction between two elements is Archforge's rule, not UML's.

Delete does not do the same to a dependency's line as to a card. Delete on a selected dependency's
line deletes the dependency from the model and from every diagram that shows it, without asking
first. The message *Dependency removed* offers **Undo**. To take the line off one diagram and keep
the dependency, take a card at one end of the line off that diagram instead.

## 8. Make a dependency's supplier where you let go

*Payments* will need a payment provider, which the shop does not model yet.

1. Choose the **Relationship** tool. Press on *Payments*'s card, drag down onto the empty canvas
   under it, and let go.

A menu opens where you let go, **Create supplier**. It says where the new supplier goes, **In
Commerce platform**, the package of this diagram, and offers **Class** and **Package**. Nothing is
made yet, and Escape closes the menu.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-dependency-supplier-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-dependency-supplier-light.png" alt="The overview with Order's dependency Pricing lookup on Shared selected, its dashed line and name between Order's card and Shared's; Properties shows its Name, its Client Class · Order with Commerce platform › Sales › Order, and its Supplier Package · Shared with Commerce platform › Shared; under Payments, the menu Create supplier, In Commerce platform, with Class and Package." width="100%">
</picture>

*The dependency Pricing lookup, and under Payments the menu that makes a new supplier.*

2. Choose **Class**. *Class 1* appears where you let go, with a dependency from *Payments* to it.
3. Press Escape, which keeps the name *Class 1*. Then press ⌘Z (Ctrl Z). One Undo takes back the
   class, its card and the dependency together.

## 9. Turn a dependency into an import

*Payment*, inside *Sales*, has an amount of *Money* too, and *places* joins *Order* to *Customer*,
which *Shared* holds. So *Sales* as a whole depends on *Shared*.

1. Click the line of *Pricing lookup* to select it. Drag the round handle at the line's end on
   *Order* onto *Sales*'s card. The same dependency now runs from *Sales* to *Shared*.

A *package import* says more. With it, the members of *Shared* become available in *Sales*.

2. With *Pricing lookup* selected, choose **Change kind** in **Properties**. The review **Change
   relationship kind** opens.
3. Open **New kind** and choose **Package import**.
4. Open **Visibility** and choose **Public**. Archforge never chooses the visibility for you.

The review says what the change does before it makes it. *Sales* is the **Importing package**,
and *Shared* is the **Imported package**. **Fields removed** lists what an import has no place
for, such as the name *Pricing lookup*. **Diagram appearances** says that the overview keeps the
line with its layout. At the foot, the review says *No changes have been made.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-conversion-review-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-conversion-review-light.png" alt="The review Change relationship kind for Pricing lookup, now from Sales to Shared, over the window: Dependency → Package import, the New kind Package import, the Importing package Sales and the Imported package Shared with their paths, the Visibility Public; under Changes, that the members of Shared become available in Sales; under Fields removed, Name: Pricing lookup and Visibility: Public; under Diagram appearances, one diagram, Commerce platform, with its line kept with its layout, one line before and after, and the label Pricing lookup removed; beside Cancel and Apply, that no changes have been made." width="100%">
</picture>

*The review says what the change does. Nothing changes until you apply it.*

5. Choose **Apply conversion**, the tick at the review's foot. A package import takes the
   dependency's place, on the same line, now labelled `«import»`.
6. Choose **Undo** in the message at the canvas's foot, or press ⌘Z (Ctrl Z). *Pricing lookup*
   comes back as it was.

Before you apply, **Cancel conversion** or Escape closes the review and changes nothing. More in
the manual:
[Moving a line's end](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#moving-a-lines-end).

## 10. Make another package's members available: an import

1. Press ⇧⌘Z (Ctrl Shift Z), or choose **Edit ▸ Redo**, to make the import again. If you have
   changed the model since, do steps 2 to 5 of
   [Turn a dependency into an import](#9-turn-a-dependency-into-an-import) again instead.
2. Click the line between *Sales* and *Shared*. It says `«import»`, and its **Visibility** in
   **Properties** says **Public**.

The import makes *Money*, *CurrencyConverter* and *Customer* available in *Sales* by their names.
Each of them stays in *Shared*. A public import also passes them on to a package that imports
*Sales*. An import brings only public members, and *Sales* leaves converting money to *Shared*, so
make *CurrencyConverter* private.

3. In **Models**, open *Shared*'s row with its arrow, then click *CurrencyConverter*.
4. In **Properties**, open **Visibility** and choose **Private**. The import now brings *Money* and
   *Customer* alone.
5. Click the import's line again. In **Properties**, open its own **Visibility**, which says what
   *Sales* passes on.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-import-visibility-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-import-visibility-light.png" alt="The overview framed on Sales and Shared, Sales's import of Shared selected, its dashed line labelled «import»; Models open on Shared's Money, CurrencyConverter and Customer; Properties shows the Package import with its Importing package Package · Sales and Imported package Package · Shared with their paths, Change kind, and its Visibility menu open on Public and Private, Private highlighted." width="100%">
</picture>

*The import's own Visibility says whether Sales passes Shared's members on.*

6. Choose **Private**.

The import is now a *package access*, and its line says `«access»`. *Money* and *Customer* are
still available in *Sales*, but *Sales* passes them on to no package.

## 11. Combine two packages: a merge

*Operations* needs each customer's name and address. *Shared*'s *Customer* has no address, and an
import would bring it as it is. Instead, give *Operations* a *Customer* of its own with what
delivery adds, and let *Operations* take in *Shared*'s. UML calls this a *package merge*: the
receiving package takes in what the merged package holds, element by element.

1. Select *Operations*'s card and choose **Open**, or press ⌘↓ (Ctrl ↓).
2. Make the class *Customer* under *Shipment*.
3. Give it the attribute *address* of type *String*.
4. In the draft row that opens under *address*, type *name* and press Enter without a type. Then
   press Escape.
5. Choose *Commerce platform* in the path bar.
6. Open the chevron beside the **Relationship** tool and choose **Package merge**.
7. Press on *Operations*'s card, drag onto *Shared*'s card, and let go.

A dashed line labelled `«merge»` joins the two cards. **Properties** shows *Operations* as its
**Receiving package** and *Shared* as its **Merged package**. Archforge matches the elements of the
two packages by name and kind. So *Operations* has one *Customer*, with *address* and *name*, and
*Money* comes in as it is. Both packages stay as they are stored.

**Validation** in **Properties** says *Not fully verified: 2 merge rule findings.* *Shared*'s
*name* is a *String*, and *Operations*'s has no type. No merge rule says which type the matched
*name* takes, so **Problems · 2** lists two rules that could not be checked, C6 and C5.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-merge-findings-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-merge-findings-light.png" alt="The overview framed on Shared and Operations: the line labelled «access» comes in to Shared from the left, and Operations's merge of Shared, a dashed line labelled «merge» with an open arrow at Shared and a problem badge, is selected; Operations's preview shows its three classes, and Models lists a Customer under both Shared and Operations; Properties shows the Package merge with its Receiving package Package · Operations and Merged package Package · Shared, Change kind, Validation with a warning mark saying Not fully verified: 2 merge rule findings., and under Problems · 2 that rules C5 and C6 could not be checked." width="100%">
</picture>

*The merge is kept, and Properties lists what its rules could not check.*

A merge rule never stops a merge. To settle these findings, give *Operations*'s *name* the type
*String*. This page leaves *name* without a type.

8. Choose the **Relationship** tool, which still draws a merge. Drag from *Shared*'s card onto
   *Operations*'s card.

Nothing is drawn. The top of the canvas says *This merge would close a cycle of merges*, names the
cycle, and ends with *Nothing was changed.*

## 12. See all that a package holds: Effective contents

*Operations* now holds more than its diagram shows. Its **Effective contents** show every element
it has in the end, whether or not its diagram places it.

1. Choose **Select**, the arrow in the toolbar. Select *Operations*'s card and choose **Open**, or
   press ⌘↓ (Ctrl ↓).
2. Choose **Effective contents** at the canvas's top right.

The tab reads *Operations · Effective*, and a band at the canvas's top left says *Effective
contents · Whole package · Read only*. Each card sits under a word that says where it comes from:

- **Local**: *Shipment* and *Warehouse*, which *Operations* owns.
- **Local + Merged**: *Customer*, one card for *Operations*'s own *Customer* matched with
  *Shared*'s, with `+ address : String` and `+ name : Type unresolved`.
- **Merged**: *CurrencyConverter* and *Money*, from *Shared*. A merge takes in private elements
  too.

One more word, **Imported**, marks what an import brings. Effective contents are a view that
Archforge works out from the model, and they change nothing in it. The band also says *Not fully
verified · 1 unresolved check*. That check is rule C6, for the two names.

## 13. Open a result's source, and come back

A result is made from the elements it comes from, its *sources*. You can't edit a result, but you
can edit its sources.

1. Click *Customer*'s card. **Properties** lists its **Sources · 2**. **Local** is *Operations*'s
   *Customer*, which gives *name* no type. **Merged** is *Shared*'s *Customer*, which gives *name*
   the type *String*.
2. Choose the arrow beside *Commerce platform › Shared › Customer*, **Open editable source**.

The overview's tab comes to the front, with *Shared*'s *Customer* selected. *Operations*'s tab
stays in Effective contents. *Shared*'s *Customer* could hold a phone number, but the shop hasn't
chosen how to store one yet, so leave its type out on purpose.

3. Click *Customer*'s card, so that the canvas takes the keys, and press ⌘↩ (Ctrl Enter). In the
   draft row, type *phone* and press Enter without a type. Then press Escape.
4. Choose **Return to Effective contents · Operations**, the arrow at the canvas's top right.

The edit changed the model, so Archforge works out the Effective contents again. Until the new
result shows, the last one stays drawn, dimmed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-effective-stale-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-effective-stale-light.png" alt="Operations's tab, Operations · Effective, just after Return to Effective contents: the band says Effective contents · Whole package · Read only, Commerce platform › Operations, Includes available elements not placed on Operations and Refreshing · Findings pending; the last result is drawn dimmed, with Refreshing effective contents… and Updating the whole package. You can continue navigating or leave this view. over the tops of Shipment and Warehouse, and Customer under Local + Merged with + address : String and + name : Type unresolved but no phone yet; Models lists phone under Shared's Customer; Properties says Select a result to see its sources." width="100%">
</picture>

*While Archforge works out the new result, the last one stays drawn, dimmed.*

When the new result shows, *Customer*'s card reads `+ phone` too.

## 14. No type, or a type unresolved

*Customer*'s card now reads `+ address : String`, `+ name : Type unresolved` and `+ phone`.
Neither *name* nor *phone* has a type here, but they say different things:

- *name* comes from two sources that disagree, and no merge rule says which one wins. The card
  says *Type unresolved*, and the band counts an unresolved check.
- *phone* comes from *Shared*'s *Customer* alone, which gives it no type. Nothing is left open,
  and the band still says *Not fully verified · 1 unresolved check*.

So *Type unresolved* asks you to decide, and a missing type is a choice the model already made.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-effective-sources-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-effective-sources-light.png" alt="Operations's Effective contents with Models folded away: the merged Customer selected under Local + Merged, reading + address : String, + name : Type unresolved and + phone; Shipment and Warehouse under Local, CurrencyConverter and Money under Merged; the band says Not fully verified · 1 unresolved check and names the unresolved type of Customer's name; Properties shows Customer, Effective result · Read only, and Sources · 2, the Local and the Merged Customer, each with its path, what it gives and its arrow, then Unresolved checks · 1, rule C6 for the two names." width="100%">
</picture>

*name has two sources that disagree. phone has no type in any source.*

1. Choose **Effective contents** to leave them.

*Operations*'s own *Customer* still holds *address* and *name* alone. *phone* is *Shared*'s, and
*Operations* has it only through its merge.

## What you did

- You showed three packages and classes from *Sales* on one diagram, and moved *Customer* with
  **Owner**.
- You deleted a default diagram with a replacement, and the elements it showed stayed in the
  model. You took a package's card off a diagram, which kept the package. Then you deleted the
  package from the model and brought it back.
- You turned a dependency into a package import, then a package access, and merged *Shared* into
  *Operations*.
- You read *Operations*'s Effective contents, edited one of their sources, and told a missing type
  from a type unresolved.

## Next

- Every message and option on these screens: the manual's
  [Walk through a shop in packages](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#walk-through-a-shop-in-packages),
  and
  [Organise the model in packages](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#organise-the-model-in-packages)
  for the details of each feature.
- A project from an earlier version, or one edited by hand, that holds a merge Archforge refuses:
  [A model that opens with broken merges](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#a-model-that-opens-with-broken-merges).
- The rules Archforge follows to work out what imports bring:
  [How Archforge reads UML](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#how-archforge-reads-uml).
- Look up a word: **[[Glossary and common questions]]**.
- Back to **[[Home]]**.
