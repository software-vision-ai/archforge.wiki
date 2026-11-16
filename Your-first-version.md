On this page you keep your first versions of a project, look back at one, and come back to what
you are working on. You make a class *Customer*, look over the change, and save it as a version.
Then you give *Customer* an attribute *email*, see what differs, show the project as it was before
*email*, and return to your current work. Each step does one thing.

It takes about ten minutes. What a version is, in short: [[Versions of your project]]. If a word is
new to you, look it up in
[Versions and branches](Glossary-and-common-questions#versions-and-branches) in the glossary.

Keys are written for macOS first, then for Windows and Linux in brackets. ⌘ is the Command key
and ⇧ is the Shift key; ↩ is Return (Enter). So ⌘↩ (Ctrl Enter) means Command and Return on a
Mac, and Control and Enter elsewhere.

## Before you start

Use a new project, so that it has no versions yet and your other work stays as it is:

1. Create a project, as in [Create a project](Getting-started#4-create-a-project), with a name
   such as *Versions tryout*.
2. Make a class diagram called *Commerce* in it, as in
   [Make the diagram](Your-first-class-diagram#1-make-the-diagram).

## Know where things are

You use three places on this page.

- **Versions** is the third icon on the narrow strip at the far left of the window, the left rail,
  below **Diagrams** and **Models**. It opens a column with **Working changes**, what changed since
  your last version, and **History**, your versions, newest first.
- **The version chip** is in the bar at the top, left of search. It says *Current work*, with a dot
  while you have unsaved changes. Click it for the list of your versions.
- **The status bar**, at the bottom of the window, says *Unsaved changes* while your current work
  differs from your last version, and *Saved* when it doesn't.

## 1. Make a change

1. In the bar at the bottom of the diagram, choose the classifier tool, just after **Select** (the
   arrow) and **Pan** (the hand). Its tooltip says **Class**.
2. Click on the canvas, type *Customer*, and press Enter.

The status bar says *Unsaved changes*. A moment later Archforge writes *Customer* to the project,
so it is kept even if Archforge stops. That is *autosave*, and it doesn't make a version.

## 2. Review it

1. In the left rail, choose **Versions**. A number on its icon says how many things changed.
2. Under **Working changes**, click *Customer*. It has **A**, for Added.

The centre says *This element was added*, and on the right *There is no version to compare with
yet.* This is your first version, so everything you made is listed as added. Click the project's
name at the top of the centre to close it.

## 3. Save a version

1. Choose **Save version…**, at the right of the **Working changes** heading. The **Save version**
   dialog says what changed.
2. In **Description**, type *Added Customer*, and choose **Save version**.

*Added Customer* is now at the top of **History**. **Working changes** says *No changes since the
last version.*, and the status bar says *Saved*. Anyone given a copy of the project can read a
description, so don't put anything secret in it.

## 4. Make another change

1. Click *Customer* on the diagram to select it.
2. Press ⌘↩ (Ctrl Enter), type *email*, press Tab, type *String*, and press Enter. Press Escape to
   close the empty row that opens next.

The status bar says *Unsaved changes* again, and the version chip shows its dot. The version
*Added Customer* stays as you saved it, without *email*.

## 5. Inspect the difference

1. Under **Working changes**, click *email*. It is listed under **Model elements**, with *Customer*
   at the end of where it is, and **A**.

*Types* and *String* are listed above it, with **A** too. *email* is the project's first use of
the type *String*, so *String*, and the package *Types* that holds it, came with it.

The centre sets your last version beside your current work. On the right it says
*Compared with the version of* and the date of *Added Customer*. The **Before** card says
*Nothing here yet*: *email* wasn't in that version. The **After** card, headed *Current work*,
shows it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-version-change-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-version-change-light.png" alt="The project Versions tryout with email open from Working changes: Types, String and email listed under Model elements, each marked A; the summary This element was added; the Before card says Nothing here yet, and the After card, headed Current work, shows the attribute email; History lists Added Customer alone." width="100%">
</picture>

*email beside your last version: it is only on the After side.*

Click the project's name at the top of the centre to close it.

**Before** is where you start from, here your last version, and **After** is where you arrive, here
your current work. [[Before and After]] goes on from here: a changed element side by side, the
**Compare** page that sets any two versions side by side, and a moved box.

## 6. Visit an earlier version

1. Click the version chip, which says *Current work* with its dot, and choose *Added Customer* in
   its list.

The project now shows as it was in *Added Customer*: *Customer* has no *email*. A banner over the
centre says *Viewing the version of*, the date, and *· Read only*, and the status bar says the same.
The chip is tinted and shows the date, with **Back to current work** beside it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-version-viewing-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-version-viewing-light.png" alt="Viewing Added Customer in the project Versions tryout: a banner over the centre says Viewing the version of, a date and Read only, with Back to current work; the version chip at the top is tinted and shows the date; Customer has no attributes; Properties is marked Read only." width="100%">
</picture>

*Added Customer in view, read only: here Customer has no email.*

A version you view is read only:

| You can | Off until you go back |
|---|---|
| Open its diagrams, select, pan and zoom | Every tool but **Select** and **Pan**, and changing the model in any way |
| Read **Properties**, marked *Read only* | Undo and redo |
| Look through **History** and step to other versions | Saving: ⌘S does nothing, and **Save version…** is off |
| Read your Chat conversations | Asking Chat anything |

Point at a control that is off to read why, usually *Read only while viewing a version*.

## 7. Return to current work

1. Choose **Back to current work**, beside the chip.

*Customer* has *email* again, the status bar says *Unsaved changes*, and you carry on where you were.
⌘Z (Ctrl Z) still takes *email* back. ⇧⌘H (Ctrl Shift H) also takes you back. Escape doesn't, so a
stray key can't lose your place.

## Your unsaved work is safe

Looking at a version never changes your current work. Your unsaved changes, your open tabs, the
selection, pan and zoom, and the steps you can undo wait, set aside, until you come back.

Before a version shows, Archforge makes sure nothing is left half done:

- If you are still typing a name, or drawing or dragging something, it says *Finish or cancel your
  edit first.* Do that, then try again.
- If Chat is changing the model, it asks *Chat is still changing the model. Stop it and go on?*
  **Stop and go on** ends Chat's reply, keeping what it wrote so far, and shows the version.
  **Keep working** leaves everything as it was.

More in the manual:
[Back to current work](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#back-to-current-work).

## What you did

- You made a change, looked it over, and saved it as the version *Added Customer*.
- You added *email*, and saw it listed as added since that version.
- You showed *Added Customer*, read only, and came back to your current work with *email* still
  there, unsaved.

To keep *email* too, save again: choose **Save version…** and call it *Added email*, or press ⌘S
(Ctrl S) to save at once with no description.

## Next

- Go on working from an earlier version, or try an idea on a branch of its own:
  [Go back to a version](Versions-of-your-project#go-back-to-a-version) and
  [Try an idea on a branch](Versions-of-your-project#try-an-idea-on-a-branch).
- Other ways to view a version, such as ⌘[ (Ctrl [) to step to an older one:
  [View an earlier version](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#view-an-earlier-version)
  in the manual.
- Compare two versions, and see why a moved box is a different change from a renamed attribute:
  **[[Before and After]]**.
- Look up a word: **[[Glossary and common questions]]**.
- Back to **[[Home]]**.
