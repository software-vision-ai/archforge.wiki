The model says that *Order* is a class. Your team may also want to say more, in its own words: that
an order is stored in a database table, and that the table is named *orders*. UML has no word for
that, so you add one. Use it whenever your team marks elements in its own way, such as "stored",
"audited" or "comes from another system".

A word of your own, such as *Entity*, with values of its own, such as the table's name, is a
*stereotype*. Stereotypes are kept in a *profile*: a package for your own additions, such as
*Persistence*. This page does it in two parts:

1. **[Define your words](#1-define-your-words)**: the profile *Persistence* and its stereotype
   *Entity*, with a *table* value. You do this once.
2. **[Apply them](#2-apply-them)**: say that *Order* is an *Entity*, stored in the table *orders*.
   You do this for each element that needs it.

Each part takes a few minutes. You need the *Commerce* model from [[Grow your class model]]. If a
word is new to you, look it up in [[Glossary and common questions]].

## 1. Define your words

You define the words once. To put them on elements, see [2. Apply them](#2-apply-them).

This part happens in **Models**, the list on the left.

**Make the profile and the stereotype**

1. In **Models**, right-click the top row: the root package, which has your project's name. (Or
   select it and press ⇧F10.)
2. Choose **New ▸**, then **Profile**. A profile appears, with its name ready to type.
3. Type *Persistence* and press Enter.
4. Right-click *Persistence*, and choose **New ▸**, then **Stereotype**.
5. Type *Entity* and press Enter. **Models** says *extends nothing yet* after it.

**Say what it is for, and what it carries**

A stereotype says which kinds of element it can go on. UML calls these kinds *metaclasses*, such
as *Class* or *Operation*.

1. Select *Entity*.
2. In **Properties**, choose **+** beside **Extends · 0**. A menu lists the kinds of element.
3. Choose **Class**. **Models** now says *extends Class*.
4. Choose **+** beside **Properties · 0**: a section inside the panel, for the values the
   stereotype carries. An editor opens, as for an attribute.
5. In **Name**, type *table*.
6. In **Type**, choose *String*.
7. Choose the check at the editor's foot.

**See it on the profile's diagram**

1. Select *Persistence*.
2. In its **Properties**, choose **Open profile diagram**.
3. Click *Entity* on the diagram, to see its **Properties** again.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-profile-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-profile-light.png" alt="The profile diagram of Persistence: a «stereotype» card Entity with table : String, under a «metaclass» card Class, joined by a line with a filled triangle at Class; Models lists Persistence with Entity under it, extends Class." width="100%">
</picture>

*A stereotype under the kind of element it extends: Entity can go on classes, and carries a table.*

The diagram shows *Entity* as a «stereotype» card under a «metaclass» card *Class*, joined by a line
with a filled triangle at *Class*. Archforge makes this diagram the first time, and adds what it
lacks each time you open it. The metaclasses are UML's own: they are not in **Models**, and you
can't rename or delete them.

- **To extend more kinds**, choose **+** under **Extends** again. You can pick Class, Interface,
  Enumeration, DataType, Property (an attribute or an association's end), Operation, Association,
  Generalization and Package. Other kinds are listed but disabled, as Archforge doesn't draw them
  yet.
- **A stereotype's values** are typed by a primitive type, an enumeration or a data type,
  including the built-in types.
- **To rename** a profile or a stereotype, rename it in **Models**. Every element that uses it
  keeps it.

Now put the words to use: **[2. Apply them](#2-apply-them)**.

More in the manual:
[Words of your own: defining a profile and its stereotypes](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#words-of-your-own-defining-a-profile-and-its-stereotypes),
and the rules in
[Profiles and stereotypes](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#profiles-and-stereotypes).

## 2. Apply them

With *Persistence* defined, you can say that *Order* is an *Entity*, stored in the table *orders*.
First a package allows the profile's words, then each element gets the ones it needs.

This part uses the profile from [1. Define your words](#1-define-your-words).

**Allow the words in a package**

1. In **Models**, select the top row, the root package.
2. In **Properties**, choose **+** beside **Applied profiles · 0**.
3. Choose *Persistence*. **Models** now says *applies Persistence* after the top row.

Everything in that package, and in the packages inside it, may now use the profile's stereotypes.

**Put a word on an element**

1. Open the *Commerce* diagram, by its tab or its row in **Diagrams**.
2. Select *Order*.
3. In **Properties**, choose **+** beside **Stereotypes · 0**. A list headed *APPLY TO ORDER* opens.
4. Choose *Entity*. (You can also type to filter the list, and press Enter.)
5. Under *«Entity»*, type *orders* in the **table** field, and press Enter.
6. Tick **Show stereotype values on this diagram**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-stereotype-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-stereotype-light.png" alt="Order selected on the Commerce diagram, its card reading «Entity» above its name and a compartment «Entity» table = &quot;orders&quot; at its foot; Properties shows Stereotypes · 1 with «Entity» and table set to orders, and Show stereotype values on this diagram ticked." width="100%">
</picture>

*«Entity» takes the place of CLASS above the name. The last compartment lists the values, on this
diagram. (The braces under Order come from [[Record rules with constraints]].)*

*Order*'s card now says *«Entity»* above its name, where it said *CLASS*, and a compartment at its
foot reads `table = "orders"`. **Models** shows *«Entity»* after *Order*. Each diagram chooses for
itself whether it shows the values. A value you have left on its default is not listed.

- **Other elements**: an interface, an enumeration, a data type, a package, an association, a
  generalization and the end of an ordinary association each have a **Stereotypes** section in
  **Properties**. For an attribute or an operation, choose its row in its class's **Properties**;
  the section is named after it. The list offers first the stereotypes that fit the element. The
  others are listed but disabled, with the reason, such as *Persistence not applied*.
- **Not yet**: the ends of an n-ary association have no **Stereotypes** section in **Properties**.
  Only an agent can put stereotypes on them, as
  [What the agent can do](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/07-agents.md#what-the-agent-can-do)
  in the manual says.
- **To remove a stereotype** from an element, choose the bin on its row. Its values go with it;
  the stereotype stays in its profile.
- **Nothing in use is lost**: while *Order* is an *Entity*, unapplying *Persistence* or deleting
  *Entity* is refused, and Archforge names what uses it.

To change the words themselves, go back to [1. Define your words](#1-define-your-words).

More in the manual:
[Label elements with your words: applying stereotypes](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#label-elements-with-your-words-applying-stereotypes),
and the rules in
[Applying stereotypes](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#applying-stereotypes).

## Next

- Something refused? See
  [When Archforge refuses a change](Glossary-and-common-questions#when-archforge-refuses-a-change).
- Record a rule, such as "an order's number is above zero": **[[Record rules with constraints]]**.
- Everything new in this version: **[[What's new in 0.13.0|New-in-0.13.0]]**.
