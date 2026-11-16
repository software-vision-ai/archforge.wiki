Version 0.14.0 lets you keep versions of your project. A *version* is the whole project as it
stood at one moment, with a line that says what it is. You can save one, look back at it, see what
changed since, and go back to it. And you can try an idea out on a branch of its own.

A version holds everything your model describes about your software system, its classes and its
databases, together with the diagrams that draw them and your skills. It doesn't hold your Chat
conversations, your settings, or the steps you can undo.

You don't need to know Dolt, Git or SQL for any of this. The words this page uses are explained
where they first appear, and again in
[Versions and branches](Glossary-and-common-questions#versions-and-branches) in the glossary.

New to Archforge? Start with [[Getting started]] and [[Your first class diagram]], and come back
here once your project holds something.

To try it all step by step, from your first change to your current work again, see
[[Your first version]].

## Your work and your versions

Your **current work** is the project as it stands now: what you see and change in the window. A
**version** is a copy of it that you saved. Going on working never changes a version you saved
earlier.

Three things look after your work, and each does a different job:

- **Autosave** writes each change to the project a moment after you make it. If Archforge or your
  computer stops, your changes are there when you open the project again.
- **A saved version** is a point you can name and come back to.
- **Undo** takes one step back, and **Redo** one step forward again, while the project is open.

The status bar at the bottom says *Unsaved changes* while your current work differs from your last
version, and *Saved* when it doesn't. More in the manual:
[Autosave, a saved version and undo](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#autosave-a-saved-version-and-undo).

## Save a version

In the left rail, choose **Versions**. **Working changes** lists what changed since your last
version. Choose **Save version…**, type what this version is in **Description**, such as
*Added Customer*, and choose **Save version**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-versions-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-versions-light.png" alt="The Versions column open on the left of a class diagram: Working changes lists contact under Model elements and Customer under Diagrams, each marked C, with Save version… beside the heading; History lists Added email above Added Customer; the version chip at the top says Current work, with a dot." width="100%">
</picture>

*Versions: what changed since your last version, then your versions under History. The dot on
the chip says you have unsaved changes.*

To save at once, with no description, press ⌘S (Ctrl S). The description stays in the project's
history, where anyone with a copy of the project can read it, so don't put anything secret in it.

More in the manual:
[Save a version](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#save-a-version).

## Look back at a version

**History**, under **Working changes**, lists your versions, newest first. Click one to see what it
changed. Choose **View this version** to show the project as it was then. The version chip, in the
bar at the top, does the same: it says *Current work* until you pick a version from its list.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-version-details-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-version-details-light.png" alt="The details of the version Added email in the centre: its date and author; the buttons View this version, Compare…, Restore this version… and Start a branch here…; three changed items, Types, String and email, each marked A; and Added Customer as the previous version." width="100%">
</picture>

*A version's details: what it changed since the version before it, and what you can do with
it.*

A version you view is *read only*: you can look, but not change it. You can open its diagrams,
select, pan and zoom, read **Properties**, and read your Chat conversations. You can't edit the
model, undo, save, or ask Chat anything until you go back. A control that is off says why when you
point at it.

To come back, choose **Back to current work**, or press ⇧⌘H (Ctrl Shift H). Escape doesn't take you
back, so a stray key can't lose your place.

More in the manual:
[Look back at a version](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#look-back-at-a-version)
and
[While a version shows](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#while-a-version-shows).

## Your unsaved work is safe

Looking at versions never changes your current work. It waits, set aside, until you come back:
your unsaved changes, your open tabs, the selection, and the steps you can undo.

Before a version shows, Archforge makes sure nothing is left half done. If you are still typing a
name or dragging a box, it asks you to finish or cancel that first. If Chat is changing the model,
it asks whether to stop Chat and go on.

More in the manual:
[Back to current work](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#back-to-current-work).

## See what changed

Archforge names each difference by what happened on the way from **Before**, where you start, to
**After**, where you arrive: **Added**, **Changed** or **Removed**. You see the changes in three
places:

- **Working changes**: from your last version to your current work.
- **Changed items**, in a version's details: from the version before it to that version.
- The **Compare** page: any two versions, or a version and your current work, side by side.

A diagram can change in two ways. A *model change* is about the elements it draws, such as a class
renamed; it reaches every diagram that draws that class. A *layout change* is about that diagram
alone, such as a box moved.

To try both step by step on the *Customer* example, see [[Before and After]]. More in the manual:
[See what changed](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#see-what-changed)
and
[A model change or a layout change](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#a-model-change-or-a-layout-change).

## Go back to a version

Viewing only looks. To go on working from an earlier version, *restore* it: choose
**Restore this version…** in its details, then **Restore**. Its content becomes your current work,
saved as a new version on top of the history.

A restore only ever adds. Every later version stays in **History**, and you can restore any of them
in turn. Unsaved changes are first saved as a version of their own, called *Before restoring* and
the date, so nothing is lost.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-restore-ask-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-restore-ask-light.png" alt="The question Restore this version? over the window, for the version Added Customer: a new version with its content is added on top of the history, the unsaved changes are saved first as a version called Before restoring and the date, and the buttons Cancel and Restore." width="100%">
</picture>

*Before a restore, Archforge says what it will do. Your unsaved changes become a version
first.*

More in the manual:
[Restore a version](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#restore-a-version).

## Try an idea on a branch

A *branch* is a separate line of work in the same project. It keeps its own versions, unsaved work
and conversations. Every project starts with one branch, `main`. Choose **+** next to **Branches**,
at the top of **Versions**, to make one from your current work, and click a branch there to switch
to it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-branches-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-branches-light.png" alt="Branches open at the top of Versions: main, and Contact details marked Current with a dot for its unsaved changes; History shows Renamed email to contact above the line Shared with main up to here; the version chip at the top names the branch Contact details." width="100%">
</picture>

*On the branch Contact details. The versions under the line are the ones it shares with main.*

Work on one branch doesn't reach another: branches can't be merged. To see how two branches
differ, compare with the other branch's latest version on the **Compare** page. Versions and
branches stay in the project on your computer.

More in the manual:
[Work on branches](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#work-on-branches).

## When something goes wrong

A save, a restore or a branch change that fails keeps your work, and says why.
The manual lists every message and what to do:
[When a save fails](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#when-a-save-fails),
[When a version can't be shown](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#when-a-version-cant-be-shown),
[When a restore doesn't finish](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#when-a-restore-doesnt-finish)
and
[When a branch change doesn't work](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#when-a-branch-change-doesnt-work).

## Next

- Step by step, from your first change to your current work again: **[[Your first version]]**.
- Step by step, Before and After, and a moved box against a renamed attribute:
  **[[Before and After]]**.
- Every screen and option for versions: the manual's chapter
  [Versions](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md).
- Look up a word: **[[Glossary and common questions]]**.
- Back to **[[Home]]**.
