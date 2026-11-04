Most software systems keep their data in a database, and Archforge models it as one more aspect
of the system, beside its classes. An ER diagram shows a relational database: tables, their
columns and keys, and the relationships between them. On this page you make a schema *Shop* with
two tables, *Customer* and *Order*, where one customer places many orders. Start in the project
from [[Getting started]]; it can hold this beside the classes of [[Your first class diagram]].

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-er-diagram-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-er-diagram-light.png" alt="An ER diagram of a shop: Customer and Order tables, each with a primary key marked PK, joined by a relationship named places; the selected Order table's columns and keys are listed in the Properties panel." width="100%">
</picture>

*Tables on the diagram show their columns, with **PK** beside a primary key and **FK** beside a
foreign key. **Properties**, on the right, lists the selected table's columns and keys.*

## 1. Make a schema

In **Models**, on the left, choose **+**. A schema appears, named *Schema 1* and ready to type.
Type *Shop* and press Enter.

## 2. Make the diagram

1. Choose the **+** at the start of the tab strip in the middle. The **New diagram** dialog opens.
2. Choose **ER diagram**. (If the dialog shows a card for each kind of diagram, choose the
   **ER diagram** card and then **Continue**.)
3. Choose the schema *Shop*, name the diagram *Shop schema*, and choose **Create**.

The empty diagram opens in its tab, with its tools in a bar at the bottom.

## 3. Add two tables

1. Choose the **Entity** tool in the bar at the bottom, then click on the canvas. A table appears
   with its name ready to type: type *Customer* and press Enter.
2. Do the same for a table *Order*, to the right of *Customer*.

## 4. Give each table a key

1. Select *Customer*. In **Properties**, choose the **+** beside **Columns**, or the **Add
   column** button beside the table on the canvas.
2. In the column's editor, name it *customer_id*, choose the type *BIGINT*, and tick **Primary
   key**. Press Enter.
3. Select *Order* and add *order_id* the same way, also a *BIGINT* primary key.

Each primary-key column shows **PK** at the left of its row on the table.

## 5. Draw the relationship

1. Choose the **Relationship** tool. It starts out drawing one-to-many: exactly one (`1`) at the
   table you start from, zero or more (`0..*`) at the one you end on. Its chevron, the small arrow
   beside it, offers other ends.
2. Press on *Customer*, drag onto *Order*, and let go.

A line now joins the two tables, with one bar at *Customer* and a crow's foot at *Order*. Archforge
also adds a foreign key to *Order*: a column that refers to *Customer*'s key, marked **FK**. Select
the line to give it a name, such as *places*.

## 6. Save

Press ⌘S (Ctrl S). The status bar says **Saved**.

You now have a schema with two tables, their keys, and a one-to-many relationship whose foreign
key Archforge made for you. ⌘Z (Ctrl Z) undoes any step, and ⇧⌘Z (Ctrl Shift Z) redoes it.

## Next

- Model the classes of the same system: **[[Your first class diagram]]**.
- Let an agent write the SQL for this schema: **[[Working with an AI agent]]**.
- Columns' types and flags, checks, indexes, domains, enum types, subtypes, sequences and views:
  [A first ER model](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/04-er-model.md)
  in the manual.
