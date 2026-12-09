On this page you grow the shop from [[Your first class diagram]] into a fuller class model. You
give an order a status, a total in money and a way to be paid, give a customer an email address,
and say how many of each product an order holds. Steps 3 to 9 each add one thing new in
version 0.12.0.

It takes about fifteen minutes. The manual's chapter
[UML structure diagrams](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md)
builds the same example, with more detail. If a word is new to you, look it up in
[[Glossary and common questions]].

Keys are written for macOS first, then for Windows and Linux in brackets. ⌘ is the Command key
and ⇧ is the Shift key; ↩ is Return (Enter). So ⌘↩ (Ctrl Enter) means Command and Return on a
Mac, and Control and Enter elsewhere.

## Before you start

You need the project and the *Commerce* class diagram from [[Your first class diagram]], with:

- the class *Customer*, with the attribute `name : String`;
- the class *Order*, with the attribute `number : Integer` and the operation `pay() : Boolean`;
- the association *places* from *Customer* to *Order*.

If you haven't made them yet, do that page first. It takes a few minutes.

## 1. Open your class diagram

If *Commerce* is still open in front of you, skip to **2. Know where things are**.

1. If your project isn't open, open it from Archforge's start screen, **Home**: choose it under
   **Recent projects**.
2. On the narrow strip at the far left of the window, choose **Diagrams**, the top icon. The
   column beside the strip now lists your diagrams.
3. Under **UML structure diagrams**, choose *Commerce*. It opens in its tab in the middle.
4. On the same strip, choose **Models**, the icon below **Diagrams**. The column now lists your
   model again.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-class-diagram-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-class-diagram-light.png" alt="A class diagram open in Archforge: classes such as Customer, Order and Payment joined by lines in the middle, the Models list on the left, and the selected Order class's attributes and operations in the Properties panel on the right." width="100%">
</picture>

*A class diagram open in Archforge. This one shows a bigger example than yours; the places are the
same: **Models** on the left, the diagram in the middle, **Properties** on the right.*

## 2. Know where things are

You use four places on this page.

- **The classifier tool** is in the bar at the bottom of the diagram, just after **Select** (the
  arrow) and **Pan** (the hand). It places a new card. Its chevron, the small arrow beside it,
  opens the *kinds menu*: **Class**, **Interface**, **Enumeration**, **Data type** and
  **Primitive type**. UML calls all of these *classifiers*. Choosing a kind there also picks the
  tool, so your next click on the canvas places a card of that kind.
- **The Relationship tool** is in the same bar, after the **Package** tool (the folder). It draws
  a line from one card to another. Its chevron opens a menu of kinds of line. Choosing a kind
  there also picks the tool. **Interface realization** and **Association class** are below a
  divider. Below a second divider are **N-ary association** and **Template binding**, which you
  don't need on this page.
- **Properties** is the panel on the right. It shows what you selected, in sections such as
  **Attributes**, **Operations** and **Literals**. Each row has a pencil that opens its editor.
- **Models** is the list on the left. It shows everything in your model as a tree, whether or
  not a diagram shows it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-classifier-kinds-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-classifier-kinds-light.png" alt="The classifier tool's kinds menu open at the bottom of a class diagram: Class ticked, then Interface, Enumeration, Data type and Primitive type." width="100%">
</picture>

*The classifier tool's kinds menu. The tick marks the kind the tool places now.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-relate-kinds-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-relate-kinds-light.png" alt="The Relationship tool's menu open over Customer and Order: Association highlighted, the other kinds of line under it, Interface realization and Association class below a divider, and N-ary association and Template binding below another." width="100%">
</picture>

*The Relationship tool's menu. This page uses Interface realization and Association class, below
the first divider.*

After it places a card or draws a line, the bar goes back to **Select**. The tool remembers its
kind, though: choose it again to place another card of the same kind. (When you start Archforge
again, the classifier tool is back to **Class**.)

## 3. An order's status: an enumeration

An order is always *Placed*, *Paid*, *Shipped* or *Cancelled*. A type with a fixed list of values
like this is an *enumeration*. Its values are called *literals*.

**Make the enumeration**

1. Open the chevron beside the classifier tool. The kinds menu opens, with **Class** ticked.
2. Choose **Enumeration**. The tool's tooltip now says **Enumeration**.
3. Click on the canvas below *Order*. A card appears with its name ready to type.
4. Type *OrderStatus* and press Enter.

The card says `«enumeration»` above its name. It has one empty compartment, for its literals.

**Add the literals inside the enumeration**

Literals are not cards of their own. You add them inside their enumeration: on its card, or in
its **Literals** section in **Properties**.

1. Click *OrderStatus* to select it.
2. Press ⌘↩ (Ctrl Enter). A draft row opens on the card.
3. Type *Placed* and press Enter. A new draft row opens under it.
4. Type *Paid* and press Enter.
5. Type *Shipped* and press Enter.
6. Type *Cancelled* and press Enter.
7. Press Escape to close the empty draft row.

The **+** at the right of the compartment, and the **Add literal** button at the card's bottom
right, do the same as ⌘↩. (On a class, that button is **Add attribute**.)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-literals-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-literals-light.png" alt="OrderStatus selected below Order, with Placed, Paid and Shipped on its card and a draft row with Cancelled typed at its end; Properties lists its literals, each with a pencil." width="100%">
</picture>

*Literals go inside their enumeration: on its card, and in its Literals section.*

**Properties** now lists the four under **Literals · 4**.

- To rename a literal quickly, double-click it on the card and type the new name.
- To rename, move up or down, or remove a literal, choose its pencil in **Properties**. Its
  editor opens. Apply your change with the check at the editor's foot, or Enter.

**Use it as a type**

1. Select *Order*.
2. Press ⌘↩ (Ctrl Enter).
3. Type *status*, press Tab, type *OrderStatus*, and press Enter.
4. Press Escape.

*Order*'s card now reads `+ status : OrderStatus`.

## 4. An order's total: a data type

An order's total is an amount of money, such as 5 euros. Any two amounts of 5 euros are the same
value: you can't tell them apart. An order is different: two orders with the same facts are still
two orders. A value with parts, which you can't tell apart from an equal one, is a *data type*.

1. Open the classifier tool's chevron and choose **Data type**.
2. Click on the canvas to the right of *OrderStatus*.
3. Type *Money* and press Enter.
4. With *Money* selected, press ⌘↩ (Ctrl Enter).
5. Type *amount*, press Tab, type *Real* (a number such as 2.5), and press Enter.
6. Type *currency*, press Tab, type *String*, and press Enter.
7. Press Escape.
8. Select *Order*, press ⌘↩, and add *total* of type *Money* the same way. Press Escape.

The card says `«dataType»` above its name. Like a class, it has a compartment for attributes and
one for operations.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-data-type-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-data-type-light.png" alt="The data type Money selected, its attributes amount and currency on its card and in Properties, with Order's total of type Money and OrderStatus beside it." width="100%">
</picture>

*Money is a data type: a value with parts, but no identity of its own.*

## 5. A customer's email: a primitive type

An email address is text, but not just any text. A *primitive type* gives a plain, single value a
name of its own. Typing *email* as *Email* rather than *String* tells everyone who reads the model
what kind of text it holds.

1. Open the classifier tool's chevron and choose **Primitive type**.
2. Click on the canvas below *Customer*.
3. Type *Email* and press Enter.
4. Select *Customer*, press ⌘↩ (Ctrl Enter), and add *email* of type *Email*. Press Escape.

The card says `«primitive»` above its name and has nothing under it. A primitive type has no
attributes and no operations, so it shows no **+** when selected.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-primitive-type-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-primitive-type-light.png" alt="The primitive type Email selected below Customer, its card showing only its name; Customer's email has the type Email." width="100%">
</picture>

*Email is your own primitive type. Its card holds only its name.*

## 6. A promise to be paid: an interface

Orders can be paid, and one day invoices might be too. An *interface* is a promise: it names what
a class offers, without saying how.

1. Open the classifier tool's chevron and choose **Interface**.
2. Click on the canvas above *Order*.
3. Type *Payable* and press Enter.
4. With *Payable* selected, press ⇧⌘↩ (Ctrl Shift Enter). A draft row opens for an operation.
5. Type *pay*, press Tab, type *Boolean*, and press Enter.
6. Press Escape.

The card says `«interface»` above its name, and has the same two compartments as a class.

## 7. Keeping the promise: interface realization

*Order* already has the operation *pay*. To say that *Order* keeps *Payable*'s promise, draw an
*interface realization* from the class to the interface.

1. Open the chevron beside the **Relationship** tool.
2. Choose **Interface realization**, below the first divider.
3. Press on *Order*, drag onto *Payable*, and let go.

A dashed line now joins them, with a hollow triangle at *Payable*. While the line is selected, the
small square at its end covers the triangle. Click on empty canvas to see it. **Properties** shows the
line's **Implementing class**, *Order*, and its **Realized interface**, *Payable*.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-realization-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-realization-light.png" alt="A dashed line from Order up to the interface Payable, selected; Properties shows the implementing class Order and the realized interface Payable." width="100%">
</picture>

*An interface realization: Order keeps the promise that Payable makes.*

## 8. The products in an order: an association class

An order holds products, and for each product, a quantity. The quantity belongs to the link
between the order and the product. A link with facts of its own is an *association class*.

**First, add the class Product**

1. Open the classifier tool's chevron and choose **Class**.
2. Click on the canvas to the right of *Order*.
3. Type *Product* and press Enter.
4. With *Product* selected, press ⌘↩ (Ctrl Enter) and add *name* of type *String*. Press Escape.

**Then draw the association class**

1. Open the chevron beside the **Relationship** tool.
2. Choose **Association class**, just below **Interface realization**.
3. Press on *Order*, drag onto *Product*, and let go. A line joins them, and a card appears above
   the line's middle with its name ready to type.
4. Type *OrderLine* and press Enter.
5. With *OrderLine* selected, press ⌘↩ and add *quantity* of type *Integer*. Press Escape.
   *OrderLine* stays selected.

The line, the card and the dashed tie between them are one element. So **Properties** shows
*OrderLine*'s ends, as it does for an association, and its attributes, as it does for a class.

6. In **Properties**, under **End at Order**, open **Multiplicity** and choose `*`.
7. Under **End at Product**, open **Multiplicity** and choose `*`.

`*` means "any number, including none".

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-association-class-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-association-class-light.png" alt="OrderLine selected: its card with quantity : Integer above the line between Order and Product, tied to the line's middle by a dashed line; Properties shows its name, its classes and its ends." width="100%">
</picture>

*OrderLine is one element: the line, its card, and the dashed tie between them.*

The card says *ASSOCIATION CLASS* above its name, in capitals, as a class card says *CLASS*.
Click the line or the card to select it. Read it as: an order holds any number of
products, and for each one, an *OrderLine* says how many.

## 9. Read only and default values: property modifiers

An order's number never changes once it is given: it is *read only*. A new order starts as
*Placed*: that is its status's *default value*. You set these in the attribute's editor, in
**Properties**.

1. Select *Order*.
2. In **Properties**, under **Attributes**, choose the pencil on *number*. Its editor opens.
3. Tick **Read only**.
4. Choose the check at the foot of the editor, or press Enter.
5. Choose the pencil on *status*.
6. Open **Default value** and choose *Placed*. Because *status* is an *OrderStatus*, the menu
   lists its literals. (For other types, you type the default value as text, such as 42.)
7. Choose the check, or press Enter.

*Order*'s card now reads `+ number : Integer {readOnly}` and `+ status : OrderStatus = Placed`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-modifiers-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-modifiers-light.png" alt="Order selected, its card reading number : Integer {readOnly} and status : OrderStatus = Placed; Properties shows the attribute editor for status, with Default value set to Placed." width="100%">
</picture>

*The attribute editor in Properties holds the property modifiers.*

The editor holds more modifiers. For example, **Derived** means the value is worked out from
other values, and **Ordered** means a list of values keeps its order. To leave the editor without
a change, choose the cross, or press Escape.
[Property modifiers](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#property-modifiers)
in the manual explains each one.

## 10. Save

Press ⌘S (Ctrl S). The status bar at the bottom says **Saved**.

## What you made

- *Customer* places any number of *Order*s, and has an *email* of the type *Email*.
- *Order* has a read-only *number*, a *status* that starts as *Placed*, and a *total* in *Money*.
  It keeps the promise of the interface *Payable*.
- *OrderLine* links an order to its products and holds each product's *quantity*.

⌘Z (Ctrl Z) undoes any step, and ⇧⌘Z (Ctrl Shift Z) redoes it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-result-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-result-light.png" alt="The finished Commerce class diagram: Customer, Order and Product in a row, Payable and OrderLine above them, and Email, OrderStatus and Money below, with two rules about Order beside its card and every element listed in Models." width="100%">
</picture>

*The shop's class model, finished. The picture also shows two rules about Order, in braces and in
a note: [[Record rules with constraints]] adds them.*

## Next

- **Go further.** Your model is ready for the features new in 0.13.0, each on its own short page:
  find an item by a key, group the kinds of a class, reuse a class as a template, record rules,
  and more. Start with **[[What's new in 0.13.0|New-in-0.13.0]]**, or go straight to
  **[[Associations that say more]]**.
- When to use which kind of element, and answers to common questions:
  **[[Glossary and common questions]]**.
- A short overview of everything new: **[[What's new in 0.12.0|New-in-0.12.0]]**.
- The other ways to do each step, and the rules behind them: the
  [reference](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#reference)
  in the manual.
- Ask an agent to extend this model: **[[Working with an AI agent]]**.
