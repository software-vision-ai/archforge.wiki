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

When you added *email* to *Customer*, *email* was listed as Added, but *Customer* itself wasn't: a
member that comes is counted once, on its own row. *String*, and the package *Types* that holds it,
were listed as Added too, because *email* was the project's first use of the type *String*.

## 1. Change an element

1. On the diagram *Commerce*, click *Customer* to select it.
2. In **Properties**, under **Attributes**, choose the pencil on *email*. Its editor opens.
3. In **Name**, change *email* to *contact*, and press Enter.

The status bar says *Unsaved changes*, and **Working changes** lists the attribute by its new name,
*contact*, under **Model elements**, with *Customer* at the end of where it is and **C** for
Changed.

## 2. See it side by side

1. Under **Working changes**, click *contact*.

The centre sets your last version beside your current work:

- The summary at the top says *1 value changed* and *The name changed from email to contact.*
- The **Before** card, headed *Version of* and the date of *Added email*, shows *email*, marked
  with a tint and −.
- The **After** card, headed *Current work*, shows *contact*, marked with a tint and +.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-change-element-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-change-element-light.png" alt="contact open from Working changes: the summary 1 value changed and The name changed from email to contact; the Before card, headed Version of and a date, shows the attribute email tinted and marked −; the After card, headed Current work, shows contact tinted and marked +." width="100%">
</picture>

*The rename side by side: email on the Before card, contact on the After card.*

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
   *Types*, *String* and *email*, each Added since *Added Customer*.
2. Choose **Compare…**. The page starts with *Added email* as **Before** and your current work as
   **After**.
3. Click the **Before** select and choose *Added Customer*. Click the **After** select and choose
   *Added email*.

The page says *3 differences* and lists *Types*, *String* and *email* as Added: going from
*Added Customer* to *Added email* adds them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-compare-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-compare-light.png" alt="The Compare page with Before set to Added Customer and After to Added email: 3 differences, all model elements, Types, String and email each marked A; History lists Renamed email, Added email and Added Customer." width="100%">
</picture>

*Added Customer as Before and Added email as After: three things were added on the way.*

4. Choose the button between the two selects. Pointing at it says **Swap Before and After**.

Now the three are Removed, since going from *Added email* back to *Added Customer* takes them away.
Swapping changes only how the differences are named, never your work or your versions. Put the
older version on the left, as Before, to read the changes the way they happened.

Click the project's name at the top of the centre to close the page.

## 4. Move a box

1. On the diagram *Commerce*, press and hold on the box *Customer*, drag it to a new place, and let
   go.

The status bar says *Unsaved changes*, and **Working changes** lists *Customer* under **Diagrams**,
with the diagram *Commerce* at the end of where it is and **C**, not under **Model elements**.

## 5. A model change or a layout change

1. Under **Working changes**, click *Customer* under **Diagrams**.

Two cards say what changed:

- **Layout** says *1 box moved* and names *Customer*.
- **Model** says *The model didn't change* and *Only the layout changed.*

Under the cards, **Before** and **After** draw the diagram as it was on each side, at one zoom. Only
the place of *Customer* differs, and on both sides the box has an outline and the word *Changed*
above it. The two drawings move together: drag or scroll either to pan both, or click a side and
press **0** to fit both again.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-change-diagram-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-change-diagram-light.png" alt="Customer open from Working changes under Diagrams: the Model card says The model didn't change and Only the layout changed; the Layout card says 1 box moved and names Customer; below, Before and After draw the box Customer in two places, outlined and marked Changed on each side." width="100%">
</picture>

*A layout change: only the place of Customer differs, and the model stays as it was.*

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
