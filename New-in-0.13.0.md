Version 0.13.0 lets a class model say things more precisely. You can look an item up by a key,
link three classes at once, group the kinds of a class, keep a type inside its class, write one
class for many types, record rules, and add your team's own words to the model. And you can ask
Claude or Codex about your model in Archforge's new Chat panel.

Archforge is a software modelling tool: one model describes a software system, and class diagrams
are one aspect of it, its databases another. Apart from Chat, everything on this page is about the
class side.

New to Archforge? Start with [[Getting started]], [[Your first class diagram]] and
[[Grow your class model]], and come back here afterwards. What came in 0.12.0 is in
[[What's new in 0.12.0|New-in-0.12.0]].

This page gives a short tour. Each part starts with an everyday example from the shop you built in
those pages, then gives the UML name, and links to a step-by-step page. New words are explained in
**[[Glossary and common questions]]**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-stereotype-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-stereotype-light.png" alt="Order selected on the Commerce diagram, its card reading «Entity» above its name and a compartment «Entity» table = &quot;orders&quot; at its foot; Properties shows its stereotype and its value." width="100%">
</picture>

*The shop's Order, marked with the team's own word «Entity», and the table it is stored in.*

## Find an item by a key

A customer and an order number pick out one order: "this customer's order 7". The number is a
**qualifier**, and the association is a **qualified association**. A small box against
*Customer*'s card shows `number : Integer`.

You add it under **Qualifiers** in an association end's section of **Properties**.
Step by step: [Find an item by a key](Associations-that-say-more#find-an-item-by-a-key).

## Link three classes at once

A customer is recommended a product from a catalogue. The link only makes sense with all three.
An association that joins three or more classes is an **n-ary association**, drawn as a diamond
with a leg to each class.

Find it in the **Relationship** tool's menu, as **N-ary association**, and click each class in
turn. Step by step: [Link three classes at once](Associations-that-say-more#link-three-classes-at-once).

## Group the kinds of a class

Every payment is made by card, by bank transfer or from a wallet, and only one way at once. A
**generalization set** groups the generalizations to one class, and says whether they cover every
case (**Complete** or **Incomplete**) and whether they may overlap (**Disjoint** or
**Overlapping**).

Select the generalizations, right-click one, and choose **Create generalization set…**. Step by
step: [Group the kinds of a class](Group-kinds-and-nest-types#group-the-kinds-of-a-class).

## Keep a type inside its class

An order's status only makes sense for orders. A type that a class owns is a
**nested classifier**. In a classifier's **Properties**, **Owner** now takes the place of
**Package**: pick a class there to move the type inside it. **Models** lists it under its class.

Step by step: [Keep a type inside its class](Group-kinds-and-nest-types#keep-a-type-inside-its-class).

## Static members, final and leaf

- A **static** member belongs to the class as a whole, such as the counter that hands out order
  numbers. The card now underlines it.
- **No subclasses (final)** on a class says nothing may be a more specific kind of it. The card
  shows `{final}`.
- **No redefinition (leaf)** on a member says a more specific class may not replace it. The card
  shows `{leaf}`.

Step by step: [[Static, final and leaf|Static-final-and-leaf]].

## One class for many types

A store of orders and a store of customers work the same way; only the types differ. A
**template** is one class with blanks for those types, its **template parameters**. Another class
**binds** it, filling the blanks in: *OrderRepository* is a *Repository* of *Order*s.

You add the blanks under **Template parameters** in **Properties**, and draw the binding with
**Template binding** in the **Relationship** tool's menu. Step by step:
[[Reuse a class with a template]].

## Record rules

"An order's number is always above zero." A rule like this is a **constraint**. You add it under
**Constraints** in **Properties**, and it shows on the diagram in braces or in a linked note.
Archforge keeps the rule exactly as you wrote it, and never evaluates it.

Step by step: [[Record rules with constraints]].

## Your own words: profiles and stereotypes

Your team wants to say that an order is stored in the table *orders*. A **stereotype**, such as
*Entity*, is a word of your own, with values of its own. A **profile** holds your stereotypes.

You make them from **New ▸** when you right-click a package in **Models**, apply the profile to a
package, and then put stereotypes on its elements. Step by step:
[[Your own modelling conventions]].

## Chat with Claude or Codex

On macOS and Linux, the Chat panel lets you ask Claude or Codex about the model you have open:
*"Which classes have no description yet?"* The agent reads the model to answer, and each thing it
reads shows as a row. Allow changes for a conversation, and it can change the model too; one step
undoes everything a question changed. Conversations are kept in the project.

Chat runs the agent's program on your computer, with your own API key or ChatGPT sign-in. Step by
step: **[[Set up Chat]]**, then **[[Chat with an agent]]**.

## Smaller changes

- The **Relationship** tool's menu has a third group, below a divider: **N-ary association** and
  **Template binding**.
- Right-click a row in **Models** for **New ▸** on a package or a profile, and **New inside**, such
  as **New inside Order ▸**, on a class.
- A static attribute or operation is now underlined on its card.
- When Chat adds attributes or operations to a class, its card grows to show them, as it does when
  you add them yourself. A card keeps its width and never shrinks by itself.

## Not sure which to use?

| You want to say | Use | Step by step |
|---|---|---|
| A related item is found by a value, such as an order by its number | Qualified association | [Find an item by a key](Associations-that-say-more#find-an-item-by-a-key) |
| A link only makes sense between three things at once | N-ary association | [Link three classes at once](Associations-that-say-more#link-three-classes-at-once) |
| The kinds of a class cover it, and whether they overlap | Generalization set | [Group the kinds of a class](Group-kinds-and-nest-types#group-the-kinds-of-a-class) |
| A type belongs inside the one class that uses it | Nested classifier | [Keep a type inside its class](Group-kinds-and-nest-types#keep-a-type-inside-its-class) |
| A member belongs to the class as a whole | Static | [Static, final and leaf](Static-final-and-leaf) |
| Nothing may be a more specific kind of a class | No subclasses (final) | [Static, final and leaf](Static-final-and-leaf) |
| A more specific class may not replace a member | No redefinition (leaf) | [Static, final and leaf](Static-final-and-leaf) |
| One class works for many types | Template, then a template binding | [Reuse a class with a template](Reuse-a-class-with-a-template) |
| A rule, such as "the number is above zero" | Constraint | [Record rules with constraints](Record-rules-with-constraints) |
| Words and values of your own, such as a table's name | Profile and stereotypes | [Your own modelling conventions](Your-own-modelling-conventions) |

[Going further](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#going-further)
in the manual has the same table, with more detail on each.

## When something is refused

Archforge refuses a change that would make the model wrong, and says why: at the top of the canvas,
or in **Properties**. [When Archforge refuses a change](Glossary-and-common-questions#when-archforge-refuses-a-change)
lists the common messages, and what to do about each.

## Next

- Start with the step-by-step pages, in any order: **[[Associations that say more]]**,
  **[[Group kinds and nest types]]**, **[[Static, final and leaf|Static-final-and-leaf]]**,
  **[[Reuse a class with a template]]**, **[[Record rules with constraints]]** and
  **[[Your own modelling conventions]]**.
- Ask an agent about your model: **[[Set up Chat]]** and **[[Chat with an agent]]**.
- Look up a word: **[[Glossary and common questions]]**.
