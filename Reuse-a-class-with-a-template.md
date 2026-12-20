Your software stores orders and finds them by their number. It stores customers too, and finds
them by their email. Both stores work the same way; only the types differ. Rather than describe the
same class twice, you can describe it once, with blanks where the types go, and fill in the blanks
for each use.

A class written with blanks is a *template*, and its blanks are its *template parameters*. Using
it with the blanks filled in is *binding* the template. This page does both, in two parts:

1. **[Define the template](#1-define-the-template)**: a *Repository* of some item type *T*, found
   by some key type *Key*.
2. **[Bind it](#2-bind-it)**: an *OrderRepository* is a *Repository* with *T* as *Order* and *Key*
   as *Integer*.

Each part takes a few minutes. You need the *Commerce* model from [[Grow your class model]], for
the class *Order*. If a word is new to you, look it up in [[Glossary and common questions]].

Keys are written for macOS first, then for Windows and Linux in brackets: ⌘↩ (Ctrl Enter) means
Command and Return on a Mac, and Control and Enter elsewhere.

## 1. Define the template

You define a template once. To use it, see [2. Bind it](#2-bind-it).

**Make the diagram and the class**

1. Choose the **+** at the start of the row of tabs in the middle of the window. The
   **New diagram** dialog opens.
2. Choose the **UML structure diagram** card, then **Continue**. Keep the **Class diagram** card,
   and choose **Continue** again.
3. In **Name**, type *Storage*.
4. Choose **Create**.
5. Choose the classifier tool (its tooltip says **Class**), and click on the canvas.
6. Type *Repository* and press Enter.

**Add its blanks**

1. With *Repository* selected, choose **+** beside **Template parameters · 0** in **Properties**.
   The parameter's editor opens.
2. In **Name**, type *T*. Leave **Kind** on **Class**, and **Constrained to** on **Any**.
3. Choose the check at the editor's foot. *T* now stands for any class.
4. Choose **+** again, and type *Key* in **Name**.
5. Open **Kind** and choose **Data type**.
6. Open **Default** and choose *Integer*. The line under the fields says what this asks of a
   binding: *Arguments for Key must be data types. Bindings that leave it out use Integer.
   Renaming or reordering keeps every binding.*
7. Choose the check.

**Use the blanks in its members**

1. With *Repository* selected, press ⌘↩ (Ctrl Enter).
2. Type *items*, press Tab, type *T*, and press Enter.
3. Press Escape.
4. In **Properties**, under **Attributes**, choose the pencil on *items*.
5. In **Multiplicity**, type `*`: a repository holds many items.
6. Choose the check.
7. Press ⇧⌘↩ (Ctrl Shift Enter).
8. Type *find*, press Tab, type *T*, and press Enter.
9. Press Escape.
10. In **Properties**, under **Operations**, choose the pencil on *find*.
11. Choose **Add parameter**.
12. Click the new row's **Name** field, and type *key*.
13. Open the parameter's type menu. The template's own parameters come first, after **None**,
    each marked *template parameter*. Choose *Key*.
14. Choose the check.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-template-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-template-light.png" alt="Repository selected on the diagram Storage, a dashed box reading T : Class and Key : DataType = Integer over its top-right corner, and items : T [*] and find(key : Key) : T on its card; Properties shows Template parameters with the editor open on Key." width="100%">
</picture>

*The dashed box over the corner lists the template's blanks, their kinds, and Key's default.*

The card shows the blanks in a dashed box over its top-right corner: `T : Class` and
`Key : DataType = Integer`. **Models** writes *template* after *Repository*. Read it as: a
repository holds any number of items of some class *T*, and finds one by a key of some data type
*Key*, a whole number unless a binding says otherwise.

*T* and *Key* are types only inside *Repository*. No other class's type menu offers them, and
**Models** doesn't list them.

- **To change a parameter**, choose the pencil on its row under **Template parameters**. Renaming
  it keeps every member that uses it.
- **To remove a parameter**, choose the red bin in its editor. You can't remove one that a binding
  fills in until you change that binding.
- **Kinds**: a parameter stands for a class, an interface, a data type, an enumeration or a
  primitive type. **Value** and **Operation** are listed, but disabled and marked *not yet*: this
  version doesn't support them.

Now use it: **[2. Bind it](#2-bind-it)**.

More in the manual:
[One class for many types: defining a template](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#one-class-for-many-types-defining-a-template),
and the rules in
[Templates](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#templates).

## 2. Bind it

*OrderRepository* is a *Repository* of orders, found by a whole number. Rather than write its
members again, you say that it *binds* the template, with *T* filled in as *Order* and *Key* as
*Integer*. Each filled-in blank is a *substitution*.

This part uses the template from [1. Define the template](#1-define-the-template).

1. On the *Storage* diagram, choose the classifier tool (its tooltip says **Class**), and click
   below *Repository*.
2. Type *OrderRepository* and press Enter.
3. Open the chevron beside the **Relationship** tool, and choose **Template binding**, the last
   row. Its tooltip says it runs from the bound class to its template.
4. Press on *OrderRepository*, drag onto *Repository*, and let go. Nothing is in the model yet:
   **Properties** shows *New template binding*, and the line stays dashed in the accent colour.
5. Under **Substitutions**, open the selector beside *T*, and choose *Order*. It lists only
   classes, since *T* stands for a class.
6. Leave *Key* as it is. It shows *Integer*, tagged *default*.
7. Choose **Apply**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-template-binding-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-template-binding-light.png" alt="OrderRepository below Repository, joined by a dashed line with an open arrowhead at Repository, labelled «bind» with T to Order and Key to Integer; Properties shows the binding and its two substitutions, Key tagged default." width="100%">
</picture>

*«bind» and the substitutions: OrderRepository is Repository with T as Order and Key as Integer.*

A dashed line with an open arrowhead at *Repository* reads `«bind» <T -> Order, Key -> Integer>`.
**Models** writes *binds Repository* after *OrderRepository*. Its card
stays empty: its members come from the template, and Archforge doesn't copy them.

If you choose **Apply** before you pick *T*, nothing is added. The draft stays open and says
*T needs an argument: pick a class. Key can keep its default.* **Cancel**, or Escape, removes the
draft and leaves the model as it was.

- **To change an argument**, select the line and pick another one under **Substitutions**. Pick
  **Default (Integer)** to go back to a parameter's default.
- **To remove the binding**, select the line and press Delete (⌫). It goes at once, and the message
  at the foot of the canvas says *Template binding removed* and offers **Undo**.
- **What is refused**: a binding between different kinds (a class binds a class template, an
  interface an interface template, a data type a data type template), a second binding of the same
  template, and deleting a class that a binding uses as an argument, such as *Order*.

To change the template itself, go back to [1. Define the template](#1-define-the-template).

More in the manual:
[Fill in a template: binding it](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#fill-in-a-template-binding-it),
and the rules in
[Template bindings](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#template-bindings).

## Next

- Something refused? See
  [When Archforge refuses a change](Glossary-and-common-questions#when-archforge-refuses-a-change).
- Add your team's own words to the model: **[[Your own modelling conventions]]**.
- Everything new in this version: **[[What's new in 0.13.0|New-in-0.13.0]]**.
