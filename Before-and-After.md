On this page you read what changed in your project: what was added, changed or removed, and
whether a diagram changed in its model or only in its layout. You go on with the project from
[[Your first version]]: you rename *email*, look at the change side by side, compare two versions,
and then move the box *Customer* to see a change that touches the diagram alone.

It takes about ten minutes. If a word is new to you, look it up in
[Versions and branches](Glossary-and-common-questions#versions-and-branches) in the glossary.

## Before you start

Use the project from [[Your first version]], with its version *Added Customer* and the attribute
*email* on *Customer*, still unsaved. Save *email* as a version of its own:

1. In the left rail, choose **Versions**.
2. Choose **Save version…**, type *Added email* in **Description**, and choose **Save version**.

**History** now lists *Added email* above *Added Customer*, and the status bar says *Saved*.

## Before and After

Every difference Archforge shows goes from **Before**, where you start, to **After**, where you
arrive. You see differences in three places, and all three list them the same way:

| Where | Before | After |
|---|---|---|
| **Working changes**, in **Versions** | Your last version | Your current work |
| **Changed items**, in a version's details | The version before it | That version |
| The **Compare** page | Your choice | Your choice |

## Added, changed and removed

Each change is named by what happened on the way from Before to After: **Added**, **Changed** or
**Removed**. In a list of changes, a letter says which: **A**, **C** or **R**. Each row also gives
the name of what changed and where it is in the model, such as the class that holds it.

The rows come in three groups, each with how many it holds:

- **Model elements**: classes, attributes, tables and the other things your model describes.
- **Diagrams**: a diagram that changed, or a box or line on one.
- **Skills**: the skills kept in the project.

When you add *email* to *Customer*, only *email* is listed, as Added. *Customer* itself isn't
listed: a member that comes is counted once, on its own row.

## 1. Change an element

1. On the diagram *Commerce*, click *Customer* to select it.
2. In **Properties**, under **Attributes**, choose the pencil on *email*. Its editor opens.
3. Change the name to *contact*, and press Enter.

The status bar says *Unsaved changes*, and **Working changes** lists the attribute under
**Model elements**, with **C** for Changed.

## 2. See it side by side

1. Under **Working changes**, click the attribute's row.

The centre sets your last version beside your current work:

- The summary at the top says *1 value changed* and *The name changed from email to contact.*
- The **Before** card, headed *Last version*, shows *email*, marked with a tint and −.
- The **After** card, headed *Current work*, shows *contact*, marked with a tint and +.

An element that came or went says *This element was added* or *This element was removed* instead,
and the side it isn't on says *Nothing here yet* or *Removed*. If another element connected to this
one also changed, **Related change**, under the cards, names it, and **Go to** opens it the same
way.

Click the project's name at the top of the centre to close it. Then save this change: choose
**Save version…**, type *Renamed email* in **Description**, and choose **Save version**.

## 3. Compare two versions

**Working changes** always starts from your last version. To set any two versions side by side, use
the **Compare** page.

1. In **History**, click *Added email*. Its details open in the centre, and **Changed items** lists
   *email* as Added since *Added Customer*.
2. Choose **Compare…**. The page starts with *Added email* as **Before** and your current work as
   **After**.
3. Click the **Before** select and choose *Added Customer*. Click the **After** select and choose
   *Added email*.

The page says *1 difference* and lists *email* as Added: going from *Added Customer* to
*Added email* adds it.

4. Choose the button between the two selects. Pointing at it says **Swap Before and After**.

Now *email* is Removed, since going from *Added email* back to *Added Customer* takes it away.
Swapping changes only how the differences are named, never your work or your versions. Put the
older version on the left, as Before, to read the changes the way they happened.

Click the project's name at the top of the centre to close the page.

## 4. Move a box

1. On the diagram *Commerce*, press and hold on the box *Customer*, drag it to a new place, and let
   go.

The status bar says *Unsaved changes*, and **Working changes** lists the change under **Diagrams**,
not under **Model elements**.

## 5. A model change or a layout change

1. Under **Working changes**, click the row under **Diagrams**.

Two cards say what changed:

- **Layout** says *1 box moved* and names *Customer*.
- **Model** says *The model didn't change* and *Only the layout changed.*

Under the cards, **Before** and **After** draw the diagram as it was on each side, at one zoom. Only
the place of *Customer* differs, and the box has an outline and the word *Changed*. The two
drawings move together: drag or scroll either to pan both, or click a side and press **0** to fit
both again.

A diagram shows part of the model, so it can change in two ways:

- A **model change** is about the elements its boxes and lines draw, such as an attribute renamed,
  as in step 1. The model is shared, so the change reaches every diagram that draws the element.
- A **layout change** is about this diagram alone: a box placed, moved, resized or taken off, or a
  line drawn, bent, relabelled or taken off. Other diagrams stay as they were.

Taking a box off a diagram is a layout change too: the element stays in the model. To keep the
new place of *Customer*, save it as a version, such as *Moved Customer*.

## What you did

- You renamed *email* and saw the change side by side, Before as − and After as +.
- You compared *Added Customer* with *Added email*, and swapped them to see Added become Removed.
- You moved *Customer* and saw a layout change, with the model as it was.

## Next

- Every card, message and key on these screens:
  [See what changed](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#see-what-changed),
  [An element side by side](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#an-element-side-by-side),
  [A diagram side by side](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#a-diagram-side-by-side)
  and
  [A model change or a layout change](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md#a-model-change-or-a-layout-change)
  in the manual.
- Go on working from an earlier version, or try an idea on a branch of its own:
  [Go back to a version](Versions-of-your-project#go-back-to-a-version) and
  [Try an idea on a branch](Versions-of-your-project#try-an-idea-on-a-branch).
- Look up a word: **[[Glossary and common questions]]**.
- Back to **[[Home]]**.
