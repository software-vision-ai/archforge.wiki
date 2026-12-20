This page is for maintainers. It says where this guide's text and pictures come from, and how to
refresh them when a feature changes.

## What lives where

- **This wiki** is the short guide for newcomers: installing, a first project, a first diagram of
  each kind, growing the class model, a glossary, and working with an agent. A *What's new* page
  tours each release's new features, and short step-by-step pages, organised by what the reader
  wants to do, take them further. Two pages set up and use Chat, three introduce versions, and one
  walks through a model in packages. It leaves details to the manual, and links to its sections.
- **One description of Archforge** is used everywhere: a software modelling tool, where class
  modelling is the first area and a system's databases are one more aspect of it. Say what exists
  today apart from what is planned; the manual's
  [What Archforge is](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/01-introduction.md)
  lists both.
- **The [user manual](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/README.md)**,
  in `docs/manual/` of the repository, covers every screen and option, together with the setup for
  agents and builds. It changes in the same pull request as the feature it describes, so it is
  always current.

## The pictures refresh themselves

Every picture in this guide is loaded from the latest release:

```text
https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-<name>-<light|dark>.png
```

`<name>` is `home`, `er-diagram`, `class-diagram` or `generate`, or one of the guide screens:

- used by [[Grow your class model]] and [[What's new in 0.12.0|New-in-0.12.0]]:
  `guide-classifier-kinds`, `guide-relate-kinds`, `guide-literals`, `guide-data-type`,
  `guide-primitive-type`, `guide-realization`, `guide-association-class`, `guide-modifiers` and
  `guide-result`;
- used by the 0.13.0 pages, [[What's new in 0.13.0|New-in-0.13.0]] and the step-by-step pages it
  links to: `guide-constraints`, `guide-static`, `guide-qualifier`, `guide-nary`,
  `guide-generalization-set`, `guide-final-leaf`, `guide-nested`, `guide-template`,
  `guide-template-binding`, `guide-profile` and `guide-stereotype`;
- used by [[UML Structure Diagrams]]: `guide-structure-overview`, `guide-structure-owner`,
  `guide-default-replacement`, `guide-default-missing`, `guide-dependency-supplier`,
  `guide-conversion-review`, `guide-import-visibility`, `guide-merge-findings`,
  `guide-effective-sources` and `guide-effective-stale`. These follow the manual's
  [Walk through a shop in packages](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#walk-through-a-shop-in-packages),
  on its own *Commerce platform* project;
- used by [[Object Diagrams]]: `guide-object-value`, `guide-object-slots`, `guide-object-link`,
  `guide-object-slot-row` and `guide-object-slot-path`. These follow the manual's
  [Walk through five object diagrams](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md#walk-through-five-object-diagrams);
- used by [[Set up Chat]] and [[Chat with an agent]]: `guide-ai-agents`,
  `guide-ai-agents-install`, `guide-chat` and `guide-chat-changes`;
- used by [[Versions of your project]]: `guide-versions`, `guide-version-details`,
  `guide-restore-ask` and `guide-branches`, the screens of the manual's
  [Versions](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/09-versions.md)
  chapter;
- used by [[Your first version]] and [[Before and After]]: `guide-version-change`,
  `guide-version-viewing`, `guide-change-element`, `guide-compare` and `guide-change-diagram`.
  These follow the two pages' own project, *Versions tryout*, step by step.

The class-model guide screens build up one example, the *Commerce* model of the manual's chapter
[UML structure diagrams](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/05-uml-class-model.md),
so `guide-result` shows that chapter's finished model, its rules included. Each page shows the
light picture, or the dark one when the reader's system is set to dark, as the README does.

The release workflow renders these pictures from the release's own commit
(`cargo xtask screens --gallery`) and attaches them to every release; no draft is made unless
they render. So when a new release is published, every picture here shows that release, and
nothing is committed to this wiki. `docs/releasing.md`, under *Screenshots*, says how they are made
and how to attach them to a release that lacks them.

To show a different screen, change `GALLERY` in `xtask/src/screens.rs` and the README's gallery
first (a test keeps the two in step). For a guide screen, add it to `WIKI_GALLERY` in the same
file instead; the README shows none of those. Then use the new name here.

## When a feature changes

1. Change the app and the manual together, in one pull request, as usual.
2. If the change alters a step on these pages, such as a button's name, a dialog's order or a
   shortcut, edit the page here once the release that ships it is published. Until then the
   guide keeps describing the release people can download.
3. Follow the changed steps once in the released app, from a new project to **Saved**.
4. Open each changed page, and see that its pictures load in both a light and a dark appearance.

The wiki is a Git repository of its own:

```sh
git clone https://github.com/software-vision-ai/archforge.wiki.git
```

Each page is one Markdown file named after its title. `_Sidebar.md` is the navigation shown beside
every page, and `_Footer.md` is the line under it.
