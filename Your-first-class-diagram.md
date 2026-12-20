A UML class diagram shows the structure of a software system: its classes with their attributes
and operations, and the relationships between them. Class modelling is where Archforge's
development started. On this page you make two classes, *Customer* and *Order*, where a customer
places many orders. Start in the project from [[Getting started]]. Afterwards,
[[Grow your class model]] builds on them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-class-diagram-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-class-diagram-light.png" alt="A UML class diagram of a commerce package: classes such as Customer, Order and Payment joined by associations, with the selected Order class's attributes and operations listed in the Properties panel." width="100%">
</picture>

*Classes on the diagram, joined by their relationships. **Models**, on the left, lists what your
project holds. **Properties**, on the right, lists the selected class's attributes and
operations.*

Keys are written for macOS first, then for Windows and Linux in brackets. ⌘ is the Command key
and ⇧ is the Shift key; ↩ is Return (Enter). So ⌘↩ (Ctrl Enter) means Command and Return on a
Mac, and Control and Enter elsewhere.

## 1. Make the diagram

1. Choose the **+** at the start of the row of tabs in the middle of the window. The
   **New diagram** dialog opens.
2. Choose the **UML structure diagram** card, then **Continue**. Keep the **Class diagram** card,
   and choose **Continue** again.
3. In **Name**, type *Commerce*.
4. Leave **Package** as it is. It shows your project's name: the package that holds everything
   in your project. Archforge makes it for you.
5. Choose **Create**.

The empty diagram opens in a tab named *Commerce*. Its open area is the *canvas*, where cards and
lines go. Its tools are in a bar at the bottom. In **Models**, the list on the left, the top row
has your project's name: that is the package your classes go in.

## 2. Add two classes

A *class* describes one kind of thing your software keeps track of, such as a customer or an
order.

1. In the bar at the bottom, choose the classifier tool, just after **Select** (the arrow) and
   **Pan** (the hand). It is the tool that places cards, and its tooltip says **Class**. (If it
   names another kind, open its chevron, the small arrow beside it, and choose **Class**.)
2. Click on the canvas, towards the left. A class appears with its name ready to type.
3. Type *Customer* and press Enter.

After placing a card, the bar goes back to **Select**. So choose the classifier tool again for
the next one:

4. Choose the classifier tool and click to the right of *Customer*.
5. Type *Order* and press Enter.

A class is a card with its name and two areas below it, called *compartments*: the upper one for
attributes, the lower one for operations.

## 3. Add attributes and an operation

An *attribute* is a fact that every customer or order holds, such as its name. An *operation* is
something it can do, such as paying.

1. Click *Customer* to select it.
2. Press ⌘↩ (Ctrl Enter). An empty row to type into, a *draft row*, opens in the attributes
   compartment. (A selected card also shows a **+** at the right of each compartment; it does the
   same.)
3. Type the name *name*.
4. Press Tab, and type the type *String*, which means text.
5. Press Enter. The card shows `+ name : String`, and a new draft row opens.
6. Press Escape to close the empty draft row.
7. Click *Order* and add the attribute *number* of the type *Integer*, a whole number, the same
   way.
8. With *Order* still selected, press ⇧⌘↩ (Ctrl Shift Enter). A draft row opens in the
   operations compartment.
9. Type *pay*, press Tab, and type *Boolean*, which means true or false. This is the operation's
   *return type*: what it gives back.
10. Press Enter, then Escape.

*Order*'s card now reads `+ number : Integer` and `+ pay() : Boolean`. The `()` marks an
operation. The `+` means *public*: other classes may use the attribute or operation.

## 4. Draw an association

An *association* is a line that says two classes are linked: a customer places orders.

1. In the bar at the bottom, find the **Relationship** tool, after the **Package** tool (the
   folder). Open its chevron, the small arrow beside it, and choose **Association**.
2. Press and hold on *Customer*, drag onto *Order*, and let go.

A plain line now joins the two cards. It is selected, so **Properties**, the panel on the right,
shows it. (To select it later, click the line.)

## 5. Set its ends

**Properties** shows the association's **Name**, and a section for each of its ends: **End at
Customer** and **End at Order**.

1. In **Name**, type *places* and press Enter.
2. Under **End at Order**, type *orders* in **Role** and press Enter. A *role* is what an end is
   called from the other side: a customer's *orders*.
3. Under **End at Order**, open **Multiplicity** and choose `*`. The *multiplicity* says how
   many take part: `*` means any number, including none.
4. Under **End at Order**, tick **Navigable**. It means that from a customer you can find their
   orders.
5. Under **End at Customer**, open **Multiplicity** and choose `1`: each order has exactly one
   customer.

The line now shows *places* at its middle, and an open arrow at *Order*, with *orders* and `*`
beside it. `1` is beside *Customer*. While the line is selected, the small squares at its ends
can cover the arrow; click on empty canvas to see it.

## 6. Save

Press ⌘S (Ctrl S). The status bar at the bottom of the window says **Saved**.

You now have two classes, their attributes, an operation, and an association that says one
customer places any number of orders. ⌘Z (Ctrl Z) undoes any step, and ⇧⌘Z (Ctrl Shift Z) redoes
it.

## Next

- Give an order a status, a total in money and a way to be paid, all new in 0.12.0:
  **[[Grow your class model]]**. A short overview is in **[[What's new in 0.12.0|New-in-0.12.0]]**.
- Look up a word: **[[Glossary and common questions]]**.
- Model the database behind these classes: **[[Your first ER diagram]]**.
- Ask an agent to extend the model: **[[Working with an AI agent]]**.
- Operations' parameters, generalizations, dependencies, packages and their own diagrams:
  [UML structure diagrams](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md)
  in the manual.
