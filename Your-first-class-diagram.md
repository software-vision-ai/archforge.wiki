A UML class diagram shows the structure of a software system: its classes with their attributes
and operations, and the relationships between them. Class modelling is where Archforge's
development started. On this page you make two classes, *Customer* and *Order*, where a customer
places many orders. Start in the project from [[Getting started]].

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-class-diagram-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-class-diagram-light.png" alt="A UML class diagram of a commerce package: classes such as Customer, Order and Payment joined by associations, with the selected Order class's attributes and operations listed in the Properties panel." width="100%">
</picture>

*Classes on the diagram, joined by their relationships. **Properties**, on the right, lists the
selected class's attributes and operations.*

## 1. Make the diagram

1. Choose the **+** at the start of the tab strip in the middle. The **New diagram** dialog opens.
2. Choose **Class diagram**. (If the dialog shows a card for each kind of diagram, choose the
   **Class diagram** card and then **Continue**.)
3. Name the diagram *Commerce* and choose **Create**. Leave **Package** as it is: Archforge
   makes the package that holds your classes, and you see it in **Models**.

The empty diagram opens in its tab, with its tools in a bar at the bottom.

## 2. Add two classes

1. Choose the **Class** tool in the bar at the bottom, then click on the canvas. A class appears
   with its name ready to type: type *Customer* and press Enter.
2. Do the same for *Order*.

A class is a card with its name and two compartments below it: attributes, then operations.

## 3. Add an attribute

1. Select *Customer* and press ⌘↩ (Ctrl Enter), or choose the **+** at the right of its
   attributes compartment. A draft row opens on the card.
2. Type the name *email*, press Tab, and type the type *String*. Press Enter: the card shows
   `email : String`, and a new draft row opens. Press Escape to stop.

For an operation, press ⇧⌘↩ (Ctrl Shift Enter) instead and type its name and its return type the
same way.

## 4. Draw an association

1. Open the chevron of the **Relationship** tool, the small arrow beside it, and choose
   **Association**.
2. Press on *Customer*, drag onto *Order*, and let go.

## 5. Set its ends

Select the line. **Properties** shows the association's name and a section for each of its ends.

1. Name the association *places*.
2. In the section for the end at *Order*, choose the multiplicity `0..*` and tick **Navigable**.
3. In the section for the end at *Customer*, choose the multiplicity `1`.

The line now has an arrow at *Order*, with the multiplicities beside its ends.

## 6. Save

Press ⌘S (Ctrl S). The status bar says **Saved**.

You now have two classes, an attribute, and an association that says one customer places any
number of orders. ⌘Z (Ctrl Z) undoes any step, and ⇧⌘Z (Ctrl Shift Z) redoes it.

## Next

- Model the database behind these classes: **[[Your first ER diagram]]**.
- Ask an agent to extend the model: **[[Working with an AI agent]]**.
- Operations' parameters, generalizations, dependencies, packages and their own diagrams:
  [A first UML class model](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md)
  in the manual.
