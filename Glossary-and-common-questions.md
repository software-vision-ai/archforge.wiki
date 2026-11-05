This page explains the words you meet on a class diagram, in plain language, and answers the
questions people new to UML often ask. The examples come from the shop in
[[Your first class diagram]] and [[Grow your class model]].

## Glossary

**Association.** A line that says two classes are linked: a customer *places* orders. Each end of the line can have a role, a multiplicity, and an arrow.

**Association class.** An association that also has facts of its own, shown as a card tied to
the line. *OrderLine* links an order and a product, and holds the *quantity*.

**Attribute.** A fact that every instance of a class holds, such as an order's *number*. On a
card it reads as its name, then its type: `number : Integer`.

**Built-in type.** A type that comes with Archforge: *String* (text), *Integer* (a whole
number), *Real* (a number such as 2.5), *Boolean* (true or false) and *UnlimitedNatural* (a whole number of
0 or more, or `*`). Archforge keeps them in a package named *Types*.

**Canvas.** The open area of a diagram, where its cards and lines go.

**Class.** One kind of thing your software keeps track of, such as a customer or an order. A
class stays itself even when its facts change.

**Classifier.** UML's word for every kind of card the classifier tool places: a class, an
interface, an enumeration, a data type or a primitive type.

**Compartment.** An area on a card, below its name. A class card has one for attributes and one
for operations; an enumeration card has one for its literals.

**Data type.** A value made of parts, with no identity of its own. Two amounts of 5 euros are the
same value, so *Money* is a data type.

**Default value.** The value an attribute starts with. A new order's *status* starts as *Placed*.

**Dependency.** A dashed line with an open arrow: one element uses another. It may join any two
classifiers.

**Derived.** A value worked out from other values, such as a total from its parts. The card shows
`/` before its name.

**Draft row.** An empty row on a card that you type a new attribute, operation or literal into.
⌘↩ (Ctrl Enter) opens one.

**Enumeration.** A type whose values come from a fixed list of names, such as *OrderStatus*:
*Placed*, *Paid*, *Shipped* or *Cancelled*.

**Generalization.** A solid line with a hollow triangle: one element is a more specific kind of
another, as a card payment is a kind of payment.

**Instance.** One real thing described by a class. Each customer of your shop is one instance
of *Customer*.

**Interface.** A promise: it names what a class offers, usually operations, without saying how
they work. *Payable* promises the operation *pay*.

**Interface realization.** A dashed line with a hollow triangle, from a class to an interface. It
says the class keeps the interface's promise: *Order* realizes *Payable*.

**Literal.** One of the names in an enumeration's list, such as *Paid*.

**Member.** An attribute or an operation of a class, or a literal of an enumeration.

**Model.** Everything you describe about your software. Each element exists once in the model,
however many diagrams show it.

**Multiplicity.** How many instances take part at one end of an association: `1` means exactly
one, `*` means any number, including none, and `1..5` means one to five.

**Navigable.** An end of an association you can follow the link to. It shows as an open arrow.

**Operation.** Something an instance can do, such as paying. On a card it reads as
`pay() : Boolean`: its name, `()`, then its *return type*, what it gives back.

**Package.** A group of elements, like a folder. Every class model has one *root package*, named
after your project, that holds everything you don't put in a package of your own.

**Primitive type.** A plain, single value with a name of its own, with nothing inside it, such as
*Email*. The built-in types are primitive types too.

**Ordered.** For something that holds several values: the values keep their order, as in a list.

**Property.** An attribute, or an end of an association. Both have a name, a type and a
multiplicity. You set an attribute's multiplicity in its editor in **Properties**.

**Property modifier.** An extra fact about a property, such as **Read only** or a **Default
value**. You set them in the property's editor in **Properties**.

**Read only.** A value that cannot change once it is set, such as an order's *number*. The card
shows `{readOnly}` after it.

**Return type.** What an operation gives back, such as *Boolean* (true or false) for *pay*.

**Role.** The name an association's end has, as seen from the other class: a customer's
*orders*.

**Static.** A value that belongs to the class as a whole, not to each instance. The card does not
mark it yet.

**Type.** What kind of value an attribute holds, or what an operation gives back. A type can be a
class, an interface, an enumeration, a data type or a primitive type.

**Unique.** For something that holds several values: each value may appear only once. It is on
unless you turn it off.

**Visibility.** Who may use a member. The `+` before a member on a card means *public*: other
classes may use it.

## Common questions

### What is the difference between an interface and a class?

A class describes real things your software keeps track of, such as orders. An interface only
describes a promise, such as "can be paid". An interface has no instances of its own: the
instances of the classes that realize it keep its promise. Use an interface when several kinds of thing should
offer the same operations, such as orders and invoices that can both be paid.

### What is the difference between interface realization and generalization?

A generalization says "is a kind of": a card payment is a kind of payment. It is a solid line to
a hollow triangle, and it joins two elements of the same kind. An interface realization says
"keeps the promise of": *Order* keeps *Payable*'s promise. It is a dashed line to a hollow
triangle, and it always runs from a class to an interface. A class can't be a kind of an
interface, so Archforge draws no generalization from a class to an interface, and says why at the
top of the canvas.

### When do I use an enumeration, and when a data type?

Use an enumeration when the value is always one name from a fixed list, such as an order's
status. Use a data type when the value is made of parts that can each vary, such as an amount and
a currency in *Money*.

### What is the difference between a data type and a primitive type?

A data type has parts: *Money* has an *amount* and a *currency*. A primitive type has no parts.
It is one plain value with its own name, such as *Email*. If the value needs attributes, make a
data type. If it is a single piece, such as a kind of text or number, make a primitive type.

### Should it be a class or a data type?

Ask: are two of them with the same facts the same thing? Two amounts of 5 euros are the same
value, so *Money* is a data type. Two customers with the same name are still two customers, so
*Customer* is a class.

### Should I draw an association or an association class?

Draw an association when the link itself has no facts: a customer *places* orders. Draw an
association class when the link has facts of its own, which belong to neither class alone: the
*quantity* of one product in one order.

### Why can't I pick some elements as a type?

Wherever you choose a type, Archforge offers the classes, interfaces, enumerations, data types and
primitive types in your model. It does not offer:

- **Associations and association classes.** They describe a link between two classes, not a kind
  of value. An association class holds its facts on its own card.
- **Literals.** A literal is one value, not a type. Choose its enumeration as the type, such as
  *OrderStatus*, and pick the literal as the **Default value** if you want the attribute to start
  with it.
- **Packages.** A package is a folder for elements, not a kind of value.

### Why won't a line join my enumeration, data type or primitive type?

An association links instances that each have an identity of their own, such as a customer and
their orders. Enumerations, data types and primitive types are plain values, so Archforge refuses
an association to them, and says why at the top of the canvas. To use one, give a class an
attribute of that type instead, such as *Order*'s `status : OrderStatus`. A *dependency*, which
says one element uses another, may join any of them. It is in the **Relationship** tool's menu.

### Why does my primitive type have no + button?

A primitive type has nothing inside it: no attributes and no operations. So there is nothing to
add, and ⌘↩ (Ctrl Enter) does nothing on it.

### Where are String, Integer and the other built-in types?

In a package named *Types*, which Archforge makes the first time you use one. You see *Types* in
**Models**, but it doesn't list the built-in types inside it. You don't need to find them there:
type their names on a card, or pick them from a type menu.

### The Multiplicity menu offers both `0..*` and `*`. Which do I pick?

Either. They mean the same thing: any number, including none. If you pick `0..*`, Archforge
shows it as `*`.

### I ticked Ordered (or Unique), and the card looks the same. Why?

**Ordered** and **Unique** matter only when an attribute can hold more than one value, so the
card shows them only then. An attribute holds one value unless you give it a multiplicity that
allows more, such as `*`, `1..*` or `0..5`. You set that in the attribute's editor in
**Properties**, under **Multiplicity**; the card then shows it in brackets, as in
`phones : String [1..*]`.

### I ticked Static, and the card looks the same. Why?

A static attribute belongs to the class as a whole, not to each instance. The card does not mark
it yet. The setting is kept in the model, and the attribute's editor shows it.

### Can I undo all of this?

Yes. ⌘Z (Ctrl Z) undoes any step, and ⇧⌘Z (Ctrl Shift Z) redoes it.

## Want more?

- [Which element do I need?](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#which-element-do-i-need)
  and the
  [reference](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#reference)
  in the manual.
- [What each line can join](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#what-each-line-can-join),
  as a table.
- Back to **[[Grow your class model]]**, or to **[[Home]]**.
