Version 0.12.0 lets a class diagram say much more about your software. Before, a class diagram
held classes and the lines between them. Now it also holds interfaces, enumerations, data types
and your own primitive types, links that carry facts of their own, and more facts about each
attribute.

New to Archforge? Start with [[Getting started]] and [[Your first class diagram]], and come back
here afterwards. What came next is in [[What's new in 0.13.0|New-in-0.13.0]].

This page gives a short tour. Each part starts with an everyday example, then gives the UML name,
and links to the matching section of the manual. To make each one yourself, follow
**[[Grow your class model]]**. New words are explained in **[[Glossary and common questions]]**.

All the examples come from one small shop: customers, the orders they place, and the products
in an order.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-result-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-result-light.png" alt="The finished Commerce class diagram: Customer, Order and Product in a row, the interface Payable and the association class OrderLine above them, Email, OrderStatus and Money below, and two rules about Order beside its card." width="100%">
</picture>

*The shop's class model at the end of Grow your class model.*

## One tool for every kind of card

The tool that places cards, at the bottom of a class diagram, used to place only classes. Now it
is the *classifier tool*: its tooltip names the kind it places, **Class** to begin with. Its
chevron, the small arrow beside it, opens a menu of kinds: **Class**, **Interface**, **Enumeration**,
**Data type** and **Primitive type**. UML calls all of these *classifiers*. Pick a kind, then
click on the canvas to place a card of that kind.

The tool keeps the kind you picked until you pick another. When you start Archforge again, it is
back to **Class**.

[The tools you will use](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#the-tools-you-will-use)
in the manual.

## Interfaces

Orders can be paid, and one day invoices might be paid too. You want to say "this can be paid"
without saying how. That promise is an **interface**. The interface *Payable* promises the
operation *pay*.

An interface card says `«interface»` above its name. You add operations and attributes to it as
you do to a class.

[Promise an operation: an interface](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#8-promise-an-operation-an-interface)
in the manual.

## Interface realization

*Order* has the operation *pay*, so it keeps *Payable*'s promise. A line that says "this class
keeps that promise" is an **interface realization**. It is a dashed line with a hollow triangle
at the interface.

Find it in the **Relationship** tool's menu, as **Interface realization**. Draw it from the class
to the interface. A class can keep several promises, and many classes can keep the same one.

[Keep the promise: interface realization](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#9-keep-the-promise-interface-realization)
in the manual.

## Enumerations and their values

An order is always *Placed*, *Paid*, *Shipped* or *Cancelled*, and nothing else. A type whose
values come from a fixed list of names is an **enumeration**. The names in the list are its
**literals**.

An enumeration card says `«enumeration»` above its name, and lists its literals. Literals are
not cards of their own: you add them inside the enumeration, on its card or in its **Literals**
section in **Properties**.
You can rename them, move them up or down, and remove them.

[Give an order a status: an enumeration](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#5-give-an-order-a-status-an-enumeration)
in the manual.

## Data types

An order's total is an amount of money, such as 5 euros. Two amounts of 5 euros are the same
value, wherever they appear. A value like this, made of parts but with no identity of its own,
is a **data type**. An order is different: two orders with the same facts are still two orders.
The data type *Money* has an *amount* and a *currency*.

A data type card says `«dataType»` above its name. Like a class, it has attributes and
operations.

[Hold an amount of money: a data type](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#6-hold-an-amount-of-money-a-data-type)
in the manual.

## Your own primitive types

An email address is text, but not just any text. You can give a plain, single value a name of its
own: a **primitive type**. The primitive type *Email* names that kind of text.

Archforge already has the built-in primitive types *String*, *Integer*, *Boolean*, *Real* and
*UnlimitedNatural*. Now you can add your own. A primitive type card says `«primitive»` above its
name, and has nothing inside it.

[Name a plain value: a primitive type](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#7-name-a-plain-value-a-primitive-type)
in the manual.

## Association classes

An order holds products, and for each product it holds a quantity. The quantity belongs to
neither the order nor the product. It belongs to the link between them. A link with facts of its
own is an **association class**. The association class *OrderLine* links *Order* and *Product*,
and holds the *quantity*.

Find it in the **Relationship** tool's menu, as **Association class**. You draw it between two
classes. A card for its facts appears above the line, tied to it by a dashed line.

[Give a link facts of its own: an association class](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#10-give-a-link-facts-of-its-own-an-association-class)
in the manual.

## Property modifiers

An attribute can now say more than its name and type. An order's number never changes once it is
given: it is **read only**. A new order starts as *Placed*: that is its status's
**default value**. Extra facts like these are **property modifiers**.

You set them in the attribute's editor in **Properties**, which you open with the pencil on the
attribute's row:

- **Default value**: the value it starts with.
- **Read only**: the value can't change once it is set.
- **Derived**: the value is worked out from other values, such as a total from its parts.
- **Static**: the value belongs to the class as a whole, not to each instance. From version
  0.13.0, the card underlines it.
- **Ordered** and **Unique**: for an attribute that holds several values, whether they keep their
  order, and whether each value may appear only once.
- **Subsets** and **Redefines**: for advanced models, how this attribute relates to another one.

An association's ends have the same modifiers, under **Modifiers** in each end's section of
**Properties**. The card shows them the UML way, such as `+ number : Integer {readOnly}` and
`+ status : OrderStatus = Placed`.

[Fix a value or set a starting value: property modifiers](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#11-fix-a-value-or-set-a-starting-value-property-modifiers)
in the manual, and
[Property modifiers](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#property-modifiers)
in its reference for what each one means.

## Not sure which to use?

| You want to describe | Use | Example |
|---|---|---|
| A thing your software keeps track of, which stays the same thing while its facts change | Class | *Order* |
| A promise of operations that several classes can keep | Interface | *Payable* |
| A value chosen from a fixed list of names | Enumeration | *OrderStatus* |
| A value made of parts, with no identity of its own | Data type | *Money* |
| A single plain value with a name of its own | Primitive type | *Email* |
| A link between two classes that has facts of its own | Association class | *OrderLine* |

[Which element do I need?](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#which-element-do-i-need)
in the manual says more.

## Next

- Make each of these yourself, step by step: **[[Grow your class model]]**.
- Look up a word, or find out when to use what: **[[Glossary and common questions]]**.
- New to Archforge? Start with **[[Getting started]]** and **[[Your first class diagram]]**.
