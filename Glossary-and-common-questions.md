This page explains the words you meet on a class diagram, in plain language, and answers the
questions people new to UML often ask. The words of Chat are in
[Chat and agents](#chat-and-agents), and those of versions in
[Versions and branches](#versions-and-branches). The examples come from the shop in
[[Your first class diagram]] and [[Grow your class model]], and from the pages on what is
[[new in 0.13.0|New-in-0.13.0]]. When Archforge refuses a change, see
[When Archforge refuses a change](#when-archforge-refuses-a-change) at the end.

## Glossary

**Applied profile.** A profile that a package allows its elements to use. Once the root package
applies *Persistence*, every element in it may carry *Persistence*'s stereotypes.

**Association.** A line that says two classes are linked: a customer *places* orders. Each end of the line can have a role, a multiplicity, and an arrow.

**Association class.** An association that also has facts of its own, shown as a card tied to
the line. *OrderLine* links an order and a product, and holds the *quantity*.

**Attribute.** A fact that every instance of a class holds, such as an order's *number*. On a
card it reads as its name, then its type: `number : Integer`.

**Binding.** Short for *template binding*: a dashed line, marked `«bind»`, from a class to a
template. It says the class is that template with its blanks filled in: *OrderRepository* binds
*Repository* with *T* as *Order*. See [[Reuse a class with a template]].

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

**Complete.** Said of a generalization set: every instance of the general class is one of its
more specific kinds. Every payment is a card payment, a bank transfer or a wallet payment. The
opposite is **Incomplete**: there may be other kinds.

**Constrained element.** An element a constraint is about. *paidInFull* constrains *Order* and
*OrderStatus*.

**Constraint.** A rule written into the model, such as `number > 0`, in any language: OCL, plain
English or another. Archforge keeps its text and the elements it is about, and never evaluates
it. See [[Record rules with constraints]].

**Data type.** A value made of parts, with no identity of its own. Two amounts of 5 euros are the
same value, so *Money* is a data type.

**Default value.** The value an attribute starts with. A new order's *status* starts as *Placed*.

**Dependency.** A dashed line with an open arrow: one element uses another. It may join any two
classifiers.

**Derived.** A value worked out from other values, such as a total from its parts. The card shows
`/` before its name.

**Disjoint.** Said of a generalization set: no instance is two of its kinds at once. A payment is
made one way only. The opposite is **Overlapping**: one instance may be several kinds.

**Draft row.** An empty row on a card that you type a new attribute, operation or literal into.
⌘↩ (Ctrl Enter) opens one.

**Enumeration.** A type whose values come from a fixed list of names, such as *OrderStatus*:
*Placed*, *Paid*, *Shipped* or *Cancelled*.

**Final.** A class, or another classifier, that nothing may be a more specific kind of. You tick
**No subclasses (final)** in its **Properties**, and the card shows `{final}` after its name. See
[[Static, final and leaf|Static-final-and-leaf]].

**Generalization.** A solid line with a hollow triangle: one element is a more specific kind of
another, as a card payment is a kind of payment.

**Generalization set.** A group of generalizations to one class, which says whether they cover
every case (**Complete** or **Incomplete**) and whether they may overlap (**Disjoint** or
**Overlapping**). Drawn as a dashed line
across them, with a label such as `method {complete, disjoint}`. See
[[Group kinds and nest types]].

**Instance.** One real thing described by a class. Each customer of your shop is one instance
of *Customer*.

**Interface.** A promise: it names what a class offers, usually operations, without saying how
they work. *Payable* promises the operation *pay*.

**Interface realization.** A dashed line with a hollow triangle, from a class to an interface. It
says the class keeps the interface's promise: *Order* realizes *Payable*.

**Leaf.** A member that a more specific class may inherit, but not replace. You tick
**No redefinition (leaf)** in its editor, and the card shows `{leaf}` after it. A class can be
leaf too. Not the same as final: see [[Static, final and leaf|Static-final-and-leaf]].

**Link.** A line that joins two objects, as an association joins their classes. *Don* is linked to
*Josh*. See [[Object Diagrams]].

**Literal.** One of the names in an enumeration's list, such as *Paid*.

**Member.** An attribute or an operation of a class, or a literal of an enumeration.

**Metaclass.** UML's own name for a kind of element, such as *Class*, *Operation* or *Association*.
A stereotype says which metaclasses it extends, that is, which kinds of element it can go on.

**Model.** Everything you describe about your software. Each element exists once in the model,
however many diagrams show it.

**Multiplicity.** How many instances take part at one end of an association: `1` means exactly
one, `*` means any number, including none, and `1..5` means one to five.

**N-ary association.** An association that joins three or more classes at once, drawn as a diamond
with a leg to each. *recommends* joins *Customer*, *Product* and *Catalog*. See
[[Associations that say more]].

**Navigable.** An end of an association you can follow the link to. It shows as an open arrow.

**Nested classifier.** A type that a class owns, rather than a package. *OrderStatus*, nested in
*Order*, is listed under *Order* in **Models**. See [[Group kinds and nest types]].

**Object.** One example of a class on an object diagram, such as *Don*, a *Person*. UML calls it an
*instance specification*. See [[Object Diagrams]].

**Operation.** Something an instance can do, such as paying. On a card it reads as
`pay() : Boolean`: its name, `()`, then its *return type*, what it gives back.

**Ordered.** For something that holds several values: the values keep their order, as in a list.

**Owner.** What holds an element. A classifier's **Owner**, in its **Properties**, is a package, a
class, an interface or an association class. Pick a class there to nest the type in it.

**Package.** A group of elements, like a folder. Every class model has one *root package*, named
after your project, that holds everything you don't put in a package of your own.

**Primitive type.** A plain, single value with a name of its own, with nothing inside it, such as
*Email*. The built-in types are primitive types too.

**Profile.** A package for your own additions to UML: it holds your stereotypes. *Persistence*
holds *Entity*. See [[Your own modelling conventions]].

**Property.** An attribute, or an end of an association. Both have a name, a type and a
multiplicity. You set an attribute's multiplicity in its editor in **Properties**.

**Property modifier.** An extra fact about a property, such as **Read only** or a **Default
value**. You set them in the property's editor in **Properties**.

**Qualified association.** An association with a qualifier on one of its ends.

**Qualifier.** A value that picks out the items at the other end of an association, such as an
order's *number*. One customer and one number pick at most one order. Drawn as a small box against
the class that does the looking up. See [[Associations that say more]].

**Read only.** A value that cannot change once it is set, such as an order's *number*. The card
shows `{readOnly}` after it.

**Redefine.** To replace, in a more specific class, a member it inherits, with one of its own.
You name the member it replaces under **Redefines** in the attribute's editor.

**Return type.** What an operation gives back, such as *Boolean* (true or false) for *pay*.

**Role.** The name an association's end has, as seen from the other class: a customer's
*orders*.

**Slot.** An object's place for one attribute of its class. It holds a value: a text, a number or
another object. See [[Object Diagrams]].

**Snapshot.** The objects, values and links of one moment. An object diagram shows a snapshot, or a
part of one.

**Specialise.** To be a more specific kind of another element. *CardPayment* specialises
*Payment*: a generalization runs from it to *Payment*.

**Static.** A member that belongs to the class as a whole, not to each instance, such as the
counter that hands out order numbers. The card underlines its row.

**Stereotype.** A word of your own, with values of its own, that you put on elements: *Order* is
an *«Entity»* stored in the table *orders*. Kept in a profile. See
[[Your own modelling conventions]].

**Substitution.** In a template binding, one blank filled in: *T* with *Order*.

**Template.** A class, an interface or a data type written with blanks for types, so that it
works for many types. *Repository* holds items of some type *T*. See
[[Reuse a class with a template]].

**Template parameter.** One of a template's blanks, such as *T* or *Key*. It stands for a class,
an interface, a data type, an enumeration or a primitive type, and may have a default.

**Type.** What kind of value an attribute holds, or what an operation gives back. A type can be a
class, an interface, an enumeration, a data type or a primitive type.

**Unique.** For something that holds several values: each value may appear only once. It is on
unless you turn it off.

**Visibility.** Who may use a member. The `+` before a member on a card means *public*: other
classes may use it.

### Chat and agents

**Agent.** An AI assistant that works on your open model: Claude or Codex in the Chat panel, or one
you connect from outside Archforge. See [[Chat with an agent]].

**Agent access.** The way an agent reaches your model. Chat gets it only while a conversation runs;
the status bar then says *Chat is using the model*.

**Allow changes to the model.** The switch under Chat's box. Off, the agent can only read your
model; on, it may change it too. It is off for every conversation you start or open again from
the list.

**API key.** A secret code from the agent's company that lets Chat use your account there, which
pays for what you ask. Archforge keeps it in your system's secure store.

**Conversation.** One chat with an agent: your questions, its replies, and what it read and
changed. Conversations are kept in the project.

**Provider.** The company that runs an agent's AI: Anthropic for Claude, OpenAI for Codex. What you
ask, and what the agent reads in your model, is sent there.

**Secure store.** Where your system keeps passwords and keys: the macOS Keychain, or the Secret
Service (such as GNOME Keyring or KWallet) on Linux. Archforge keeps your API keys there. A ChatGPT
sign-in never goes there.

**Sign in with ChatGPT.** A way to use Codex with your ChatGPT plan instead of an API key. The codex
program keeps the sign-in in its own files, in Archforge's private settings folder, which other
users of your computer can't open. It's an ordinary file there, not in the secure store.

**Test message.** One short message, sent from **Settings ▸ AI Agents** with **Send test message**,
to check that an agent answers. It uses a little of your plan or credit.

**Turn.** One question in a conversation and everything it caused. Everything a turn changed is one
step you can undo, as long as nothing else changed the model meanwhile.

### Versions and branches

These words need no knowledge of Dolt, Git or SQL. See [[Versions of your project]].

**After.** In a comparison, where you arrive: your current work, or the later version.

**Autosave.** Archforge writing each change to the project a moment after you make it, so a crash
doesn't lose it. What autosave writes is not a version.

**Before.** In a comparison, where you start from: your last version, or an earlier one.

**Branch.** A separate line of work in the same project, with its own versions, unsaved work and
conversations. Every project starts with one, `main`. Branches can't be merged.

**Compare.** The page that sets two versions, or a version and your current work, side by side.

**Current work.** The project as it stands now: what you see and change in the window.

**Description.** The line that says what a version is, such as *Added Customer*. Anyone with a copy
of the project can read it.

**History.** The list of a project's versions, newest first, in **Versions**.

**Layout change.** A change to one diagram alone, such as a box moved. The model stays as it was.

**Model change.** A change to an element, such as a class renamed. It reaches every diagram that
draws the element.

**Read only.** How a version shows while you view it: you can look, but not change anything.

**Restore.** Making an earlier version your current work again. It is saved as a new version, and
every later version stays.

**Unsaved changes.** What you changed since your last version. The status bar says so.

**Version.** The whole project as it stood at one moment, saved with a description. Going on
working never changes it.

**Version chip.** The control in the bar at the top, left of search, that says *Current work* or
the version you are viewing. Click it for the list of versions.

**Working changes.** The list, in **Versions**, of what changed since your last version.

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

### How can I tell that a member is static?

Its row is underlined, on the card and in **Properties**. A static member belongs to the class as
a whole, not to each instance. (Before version 0.13.0, the card didn't mark it.)

### What is the difference between final and leaf?

Both stop something, but different things. **Final** is about kinds: nothing may be a more
specific kind of a final class. **Leaf** is about members: a more specific class may inherit a
leaf member, but not replace it. A final class can have members that are not leaf, and a class
with leaf members can still have more specific kinds.

### Should it be a qualifier or an attribute?

An attribute is a fact each instance holds: an order's *number*. A qualifier is the same value
used to look an order up from the other end: one customer and one number pick one order. You can
have both. The qualifier is not an attribute, so the card doesn't list it under the class.

### Does Archforge check my constraints?

No. It keeps the rule's text exactly as you typed it, and the elements it is about. It never reads
the text for meaning, so it never tells you when the model or your data breaks the rule. It only
refuses a rule with no text, and drops an element from a rule when you delete that element.

### Why is my bound class's card empty?

A class that binds a template gets its members from the template: Archforge doesn't copy them.
*OrderRepository*'s card stays empty, and the `«bind»` line says where its members come from.

### Why can't I put a stereotype on some elements?

- **The stereotype is listed but disabled.** Its reason says why: *Persistence not applied* means
  no package around the element applies the profile; *properties only*, or a similar reason, means
  the stereotype extends another kind of element.
- **There is no Stereotypes section at all.** The model has no stereotype yet, or the element is
  an end of an n-ary association. Those ends have no **Stereotypes** section in **Properties** yet;
  only an agent can put stereotypes on them.

### Can I undo all of this?

Yes. ⌘Z (Ctrl Z) undoes any step, and ⇧⌘Z (Ctrl Shift Z) redoes it. That includes what Chat
changed: everything one question changed is one step, as long as nothing else changed the model
while the agent answered.

### Is my unsaved work safe while I look at an old version?

Yes. Viewing a version changes neither your current work nor your versions. Your unsaved changes,
open tabs and undo steps wait until you choose **Back to current work**. See
[[Versions of your project]].

### Can I join two branches together?

No. Branches can't be merged: work on one branch doesn't reach another. The **Compare** page shows
how two branches differ.

### What does Chat send, and to whom?

Your question, the chips above the box, the conversation so far, and everything the agent reads in
your model go to the agent's provider, Anthropic or OpenAI. Your files, your other projects and your
other conversations don't. A question that holds one of your saved API keys isn't sent at all. The
manual lists it exactly:
[What is sent to the provider](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/07-agents.md#what-is-sent-to-the-provider).

### Can I use my Claude subscription in Chat?

No. Chat uses Claude with an API key from your Anthropic account only. Codex works with your
ChatGPT plan or with an OpenAI API key. See [[Set up Chat]].

## When Archforge refuses a change

Archforge refuses a change that would make the model wrong. Nothing changes, and it says why: at
the top of the canvas when you draw, or in **Properties**, under the field or in the editor. These
are the messages you are most likely to meet with the features of 0.13.0. The names in them are
the ones from the step-by-step pages, and *Commerce platform* is the project's name from
[[Getting started]]; yours shows your own names.

| You tried to | Archforge says | What to do |
|---|---|---|
| Draw a generalization to a final class | *CardPayment is final: nothing may specialise it. Clear "No subclasses" in its Properties first.* | Draw it to another class, or clear **No subclasses (final)** on *CardPayment*. |
| Tick **No subclasses (final)** on a class that already has more specific kinds | *Payment has 3 subclasses: CardPayment, BankTransfer and WalletPayment. Remove those generalizations before making it final.* | Use **Select the 3 generalizations**, delete them from the model, then tick the box again. |
| Pick a leaf member under **Redefines** | *amount is leaf: nothing may redefine it. Clear "No redefinition" on it first.* | Leave it, or clear **No redefinition (leaf)** on *Payment*'s *amount*. |
| Tick **No redefinition (leaf)** on a member that is already replaced | *CardPayment::amount redefines it. Remove that redefinition first.* | Set that attribute's **Redefines** to **None**, then tick the box again. |
| Apply a constraint with an empty **Expression** | *Type an expression. A constraint without one states no rule.* | Type the rule, or choose the cross to leave the editor. |
| Apply a qualifier with no name | *Type a name: a qualifier without one picks nothing.* | Type a name in **Name**. |
| Give an end two qualifiers with the same name | *This end already has a qualifier named number. Pick another name.* | Choose another name. Names are compared without case. |
| Click an enumeration, a data type or a primitive type while drawing an n-ary association | *An n-ary association joins classes and interfaces* | Click a class or an interface. To use a value type, give a class an attribute of that type. |
| Press Enter with only two ends of an n-ary association | *An n-ary association needs three ends or more: click another class* | Click a third class, then press Enter. For two classes, draw an ordinary association. |
| Remove an end from an n-ary association with three ends | *Two ends would remain* | Choose **Keep 3 ends** to change nothing, or **Make it binary** for an ordinary association. |
| Group generalizations to different classes in one set | *… A set groups generalizations of one class.* (the action stays disabled) | Select only the generalizations to one class. |
| Move the end of a generalization that is in a set | *CardPayment → Payment is in method, which groups the specialisations of Payment. Remove it from the set before reconnecting it to WalletPayment.* | Take it out of the set under **Members**, then move it. |
| Give two template parameters the same name | *Repository already has a template parameter named T. Pick another name.* | Choose another name. |
| Remove a template parameter that a binding fills in | *OrderRepository binds T -> Order. Change or remove that binding first, then remove T.* | Use **Show the binding**, change or remove it, then remove the parameter. |
| Choose **Apply** on a new binding without an argument | *T needs an argument: pick a class. Key can keep its default.* | Pick an argument under **Substitutions**, then **Apply**. |
| Draw a template binding to a class with no template parameters | *A binding ends at a template: a class, an interface or a data type with template parameters* | Give the class a template parameter first, or draw to a template. |
| Bind the same template twice from one class | *This one binds that template already* | Select the existing binding and change its arguments. |
| Bind a template of another kind, such as a class to an interface template | *A template is bound by a classifier of its own kind* | Bind a class to a class template, an interface to an interface template, a data type to a data type template. |
| Pick an **Owner** that is greyed out | The reason at the right of the row, such as *itself*, *owns none*, or *class Priority already holds that name* | Pick a package, a class, an interface or an association class without a type of that name. |
| Apply a stereotype that is greyed out in the list | The reason beside it, such as *Persistence not applied* | Apply the profile to the element's package first, under **Applied profiles**. |
| Unapply a profile that elements use | *Persistence is in use in Commerce platform: «Entity» on Order. Remove those first.* | Use **Show the use**, remove the stereotype from those elements, then try again. Deleting a stereotype or a profile in use is refused the same way, naming its uses. |

Every refused change leaves the model as it was, so there is nothing to undo.

## Want more?

- [Which element do I need?](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#which-element-do-i-need)
  and the
  [reference](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#reference)
  in the manual.
- [What each line can join](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#what-each-line-can-join),
  as a table.
- The step-by-step pages for 0.13.0: start from **[[What's new in 0.13.0|New-in-0.13.0]]**.
- Back to **[[Grow your class model]]**, or to **[[Home]]**.
