Welcome to the Archforge guide.

**Archforge** is a free software modelling tool for macOS, Windows and Linux. You describe a
software system as a model and draw it on diagrams, by yourself or, on macOS and Linux, together
with an AI agent. The agent works in the same open model as you, every change it makes appears on
screen as it happens, and you can undo any of them.

Today a model can hold two aspects of a system:

- **Its classes**, on UML structure diagrams: classes with their attributes and operations, grouped
  in packages, and the relationships between them. A class diagram also holds interfaces,
  enumerations, data types and primitive types, templates, rules, and your own stereotypes. Class
  modelling is where Archforge's development started.
- **Its databases**, on ER diagrams: tables with their columns and keys, and the relationships
  between them. A database is one part of a software system, so it lives in the same model.

More aspects of a system, such as its architecture, are planned but not in Archforge yet.

This guide takes you from installing Archforge to a saved project with your first diagram, in a few
short pages. You don't need to build anything or read any code.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-class-diagram-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-class-diagram-light.png" alt="Archforge with a project open: the Models list on the left, a UML class diagram of a commerce package in the middle, and the selected Order class's attributes and operations in the Properties panel on the right." width="100%">
</picture>

*Archforge with a project open: what the project holds on the left, a diagram in the middle, and
the details of what you selected on the right.*

## Start here

1. **[[Getting started]]**: install Dolt and Archforge, create a project, and save it.
2. Model your first part of a system, whichever you need first:
   - **[[Your first class diagram]]**: two classes, their attributes, and an association between
     them.
   - **[[Your first ER diagram]]**: the database behind them: two tables, their keys, and the
     relationship between them.
3. **[[Grow your class model]]**: add an enumeration, a data type, a primitive type, an
   interface and an association class to your classes, step by step.
4. **Go further**, when your model needs it: **[[UML Structure Diagrams]]**, to build a model in
   packages, **[[Object Diagrams]]**, to check your classes against a real example, the step-by-step
   pages for [what is new in 0.13.0](#new-in-0130), below, and **[[Versions of your project]]**, to
   keep versions and look back at them.
5. **Work with an AI agent**:
   - **[[Set up Chat]]**: install Claude or Codex, add your key or sign in, and let Chat use the
     model.
   - **[[Chat with an agent]]**: ask about your model, let the agent change it, and undo what it
     did.
   - **[[Working with an AI agent]]**: connect an agent of your own, and hand it work with
     Generate.

Most pages take a few minutes. The pages are also listed in the sidebar.

## New in 0.16.0

**Object diagrams**: show one real example of your classes, with objects, their values and the links
between them. Archforge reports where an example no longer fits its classes.

- **[[Object Diagrams]]**: step by step, build five small examples, from one value to objects that
  hold other objects.
- The manual's
  [Walk through five object diagrams](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#walk-through-five-object-diagrams)
  builds the same five.

## New in 0.15.0

**Packages on UML structure diagrams**: show packages and classes from anywhere in the model on one
diagram, choose which diagram a package opens, and join packages with dependencies, imports and
merges. Effective contents show all that a package holds in the end, and where each part comes
from.

- **[[UML Structure Diagrams]]**: step by step, build a shop in packages, from its first package to
  what one of them holds in the end.
- The manual's chapter
  [UML structure diagrams](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md)
  covers every screen and message. Its
  [Walk through a shop in packages](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#walk-through-a-shop-in-packages)
  builds the same shop.

## New in 0.14.0

**Versions**: save a version of your project with a line that says what it is, look back at it,
see what changed, restore it, and try an idea out on a branch. Your unsaved work stays safe while
you look.

- **[[Versions of your project]]**: what each of these does, in short.
- **[[Your first version]]**: step by step, save a version, see what changed, look back at it,
  and return to your current work.
- **[[Before and After]]**: read what was added, changed or removed, compare two versions, and
  tell a model change from a layout change.
- The manual's chapter
  [Versions](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md)
  covers every screen and message.

## New in 0.13.0

**Chat**: ask Claude or Codex about your model in Archforge's Chat panel, on macOS and Linux. With
your permission it changes the model, and one step undoes what a question changed. Start with
**[[Set up Chat]]**, then **[[Chat with an agent]]**.

Class models can now say things more precisely: look an item up by a key, link three classes at
once, group the kinds of a class, keep a type inside its class, write one class for many types,
record rules, and add your team's own words.

- **[[What's new in 0.13.0|New-in-0.13.0]]**: a short tour, with an everyday example of each.
- Step by step, each on the shop from [[Grow your class model]]:
  - **[[Associations that say more]]**: find an item by a key, and link three classes at once.
  - **[[Group kinds and nest types]]**: group the kinds of a class, and keep a type inside its
    class.
  - **[[Static, final and leaf|Static-final-and-leaf]]**: members of the class as a whole, and two
    restrictions.
  - **[[Reuse a class with a template]]**: define a template, then bind it.
  - **[[Record rules with constraints]]**: write rules into the model.
  - **[[Your own modelling conventions]]**: define a profile and its stereotypes, then apply them.
- Something refused? [When Archforge refuses a change](Glossary-and-common-questions#when-archforge-refuses-a-change)
  explains the messages.

## New in 0.12.0

Class diagrams now hold interfaces, enumerations, data types, your own primitive types,
association classes, and more facts about each attribute.

- **[[What's new in 0.12.0|New-in-0.12.0]]**: a short tour of each, with an everyday example.
- **[[Grow your class model]]**: make each one yourself, on the shop from your first class
  diagram.
- **[[Glossary and common questions]]**: the words in plain language, and when to use what.

## Want more detail?

The [user manual](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/README.md)
covers every screen and option: the workspace, packages, the database details, skills, Chat and
agent access, and versions.
This guide links to its chapters where they go further.

Something doesn't work, or doesn't look like the pictures? See
[Help and support](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/08-help-and-support.md),
or [open an issue](https://github.com/software-vision-ai/archforge/issues).

Maintainers: [[Keeping this guide current]] says how the pages and pictures are refreshed.
