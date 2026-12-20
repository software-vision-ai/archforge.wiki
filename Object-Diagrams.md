A class diagram says what may be: a *Person* may be the father of a *Person*. An object diagram shows
what is, in one example: *Don* is the father of *Josh*. Draw one to check a class diagram against a
real case, or to explain it to somebody.

On this page you rebuild the five examples that the UML specification draws, UML 2.5.1's Figures
9.28 to 9.32. Each adds one idea. Five words to know first:

- An **object** is one instance of a class. *Don* is an object of the class *Person*. UML's own term is
  *instance specification*.
- A **slot** is an object's place for one attribute of its class. An *Address* with a street name has a
  slot for *streetName*.
- A **value** is what a slot holds: a text, a number or another object.
- A **link** joins two objects, as an association joins their classes.
- A **snapshot** is the objects, values and links of one moment. An object diagram shows a snapshot,
  or a part of one.

Keys are written for macOS first, then for Windows and Linux in brackets: ⌘↓ (Ctrl ↓) means Command
and the Down arrow on a Mac, and Control and the Down arrow elsewhere.

## 1. Make a package for each subject

1. Start a project as in [Create a project](Getting-started#4-create-a-project), and name it
   *Object examples*.
2. Choose the **+** at the start of the row of tabs. Choose the **UML structure diagram** card and
   **Continue**, keep the **Class diagram** card and choose **Continue** again. In **Name**, type
   *Commerce*, and choose **Create**.
3. Choose the **Package** tool (the folder), click on empty canvas, type *Places* and press Enter.
4. Make the packages *Links* and *Shapes* beside it the same way.

Each package comes with a class diagram of its own, named like it. The classes go there, and the
objects on object diagrams beside it. If making a class, an attribute or an association is new to
you, do [[Your first class diagram]] first: the steps here only name them.

## 2. An object that is one value (Figure 9.28)

An object can stand for one plain value, such as the name of a street.

1. On *Commerce*, select *Places* and choose **Open** on its card, or press ⌘↓ (Ctrl ↓).
2. Add the class *Address* with the attributes `streetName : String` and `streetNumber : Integer`.
3. Choose the **+** at the start of the tab strip, then the **UML structure diagram** card and
   **Continue**, then the **Object diagram** card and **Continue**. In **Name**, type *Values*.
   **Package** shows the package of what you have selected, here *Places*. If it shows another one,
   choose *Places*. Then choose **Create**.
4. Choose the **Object** tool, the first after **Pan**, and click on the canvas. Type *streetName* and
   press Enter.
5. In **Properties**, choose the **+** of **Classifiers**, then *String*. The card reads
   `streetName : String`: the object's name, a colon and what it is an instance of. The line under it
   says that it is an instance. (The menu offers *String* because *Address* uses it: a built-in type
   is there once an attribute has it.)
6. In **Value**, type *S. Crown Street*, without quotes, and press Enter.
7. The card is now too narrow. Drag the handle at its lower right corner to the right until the whole
   text shows.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-object-value-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-object-value-light.png" alt="Figure 9.28 on the object diagram Values: the card streetName : String, underlined, then = &quot;S. Crown Street&quot; after it, smaller and muted." width="100%">
</picture>

## 3. An object with slots (Figure 9.29)

Most objects have a slot for each fact you know of them.

1. Make a second object diagram in the package *Places*, as in step 3 of section 2, named *Slots
   with values*.
2. Place an object named *myAddress* on it, and choose *Address* for its **Classifiers**. **Slots** now
   lists the attributes of *Address*, each *not shown*.
3. Under *streetName*, type *S. Crown Street* and press Enter. Under *streetNumber*, type *381* and
   press Enter. The card lists a row for each.
4. Under *streetNumber*, tick **Show type on this diagram**. Its row now reads
   `streetNumber : Integer = 381`.
5. Make the card wider, until its name and both rows show whole.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-object-slots-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-object-slots-light.png" alt="Figure 9.29 on the object diagram Slots with values: the card myAddress : Address, underlined, over the rows streetName = &quot;S. Crown Street&quot; and streetNumber : Integer = 381." width="100%">
</picture>

An example says only what you want it to say. Leave an attribute at *not shown* and the card leaves
it out, which is no mistake.

## 4. Two objects and a link (Figure 9.30)

A link needs an association to follow, so the association comes first. Here both its ends are at one
class.

1. Go back to the tab *Commerce* and open *Links*. Add the class *Person*.
2. Choose the **Relationship** tool with the kind **Association**. Press on *Person*, drag a little way
   and let go on the same card. A line leaves *Person* and comes back to it.
3. **Properties** shows two sections named **End at Person**. Type *father* in the **Role** of the
   first and press Enter, then *son* in the **Role** of the second and press Enter.
4. Make an object diagram named *Father and son* in the package *Links*. Place *Don* on the left and
   *Josh* on the right, and choose *Person* for the **Classifiers** of each.
5. Choose the **Link** tool, after **Object**. Press on *Don*, drag onto *Josh* and let go.

A line joins the two, with *father* at *Don* and *son* at *Josh*. The object you start from takes the
association's first end. The line has no multiplicity: that says how many there may be, and a link is
one.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-object-link-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-object-link-light.png" alt="Figure 9.30 on the object diagram Father and son: Don : Person and Josh : Person joined by a line, with father under the line at Don's end and son at Josh's." width="100%">
</picture>

## 5. A slot that holds an object (Figure 9.31)

A value can be an object too.

1. Go back to the tab *Commerce* and open *Shapes*. Add the class *Area*, then the class *Window* with
   the attribute `size : Area`.
2. Make an object diagram named *Window and area* in the package *Shapes*. Place an object on the
   left and press Enter without typing a name, then choose *Window* for its **Classifiers**. The
   card reads `: Window`, some window that needs no name.
3. Place *medium* on the right, and choose *Area* for its **Classifiers**.
4. Select `: Window`. Under **Slots**, open the list of *size* and choose *medium : Area*.

The card lists `size = medium`. The slot holds the object itself and not its name: rename *medium*, and
the row says the new name.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-object-slot-row-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-object-slot-row-light.png" alt="Figure 9.31 on the object diagram Window and area: : Window with the row size = medium, and medium : Area beside it, no line between them." width="100%">
</picture>

## 6. The same slot drawn as a line (Figure 9.32)

A row says little when you want to see what belongs to what. The same value can be a line.

1. With `: Window` selected, tick **Show as path on this diagram** under *size*. The row leaves the
   card, and a line with an open arrow runs to *medium*, with *size* beside the arrow.
2. The card keeps the height it had with the row, so the line bends. Drag the handle at its lower
   right corner up until the card is as high as *medium*'s, and the line runs straight.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-object-slot-path-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-object-slot-path-light.png" alt="Figure 9.32 on the object diagram Window and area: : Window without a row, joined to medium : Area by a line with an open arrow and size at medium." width="100%">
</picture>

This line is not a link. It follows an attribute and no association, and it has an arrow at the value.
Untick the box and the row comes back: the model is the same either way.

## How these differ from the printed figures

The words are the specification's. The look is Archforge's own: rounded cards, *OBJECT* above each
name, text at the left, an object's name in bolder type than its class, straight quotes, and a space on
each side of the colon. In Figure 9.28 the specification prints the value under the name. It allows the
form after `=` too, which Archforge writes, in smaller and lighter type.

## What you did

- You gave an object a plain value, then slots with values.
- You linked two objects through the association of their class.
- You put one object into another's slot, and showed that slot as a row and as a line.

## Next

- Every option for [objects](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#objects-on-a-diagram),
  [links](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#links-between-objects),
  [links that are objects too](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#link-objects) and
  [slots drawn as lines](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#slots-drawn-as-paths), in the manual.
- What Archforge reports
  [when an example no longer fits its classes](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#when-an-example-no-longer-fits-its-classes).
- Let an agent
  [build the same five figures](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/07-agents.md#rebuild-the-specifications-object-diagrams).
- Look up a word: **[[Glossary and common questions]]**.
- Back to **[[Home]]**.
