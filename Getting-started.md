This page takes you from nothing installed to a saved project. Shortcuts are given for macOS first,
then for Windows and Linux in brackets: ⌘S (Ctrl S).

## 1. Install Dolt

Archforge keeps every project in [Dolt](https://docs.dolthub.com/introduction/installation), a
database that remembers each version of what you save. Install Dolt 2.6 or a later 2.x first,
from [Dolt's installation page](https://docs.dolthub.com/introduction/installation). On macOS you
can also run `brew install dolt`.

If Archforge can't find Dolt, Home tells you so at the top: **Install Dolt** opens Dolt's
installation page, and once Dolt is installed, **Look again** finds it.

## 2. Install Archforge

Download the package for your system from the
[latest release](https://github.com/software-vision-ai/archforge/releases/latest):

| System | Download | To install |
|---|---|---|
| macOS 11 or later | the `.dmg` | Open it and drag Archforge to Applications. |
| Windows 10 or later | the `.msi` (x64, or ARM64 for Windows on ARM) | Run the installer. |
| Linux (x86_64 or aarch64) | the `.AppImage`, `.deb` or `.rpm` | Make the AppImage executable and start it, or install the package. |

The packages are not signed yet, so the first time you open Archforge your system asks first:

- **macOS** says it cannot check Archforge for malicious software. Open **System Settings** →
  **Privacy & Security**, and next to the message about Archforge choose **Open Anyway**.
- **Windows** SmartScreen says it protected your PC. Choose **More info**, then **Run anyway**.

## 3. Open Archforge

Start Archforge as you start any application. It opens on **Home**, where you start a new project,
open one, and come back to the projects you used recently.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-home-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-home-light.png" alt="Archforge's Home screen: a New project card with Create project, an Open a project card with Browse files, and Pinned folders and Recent projects below them." width="100%">
</picture>

*Home: **New project** and **Open a project** at the top, your pinned folders and recent projects
below.*

## 4. Create a project

1. On the **New project** card, choose **Create project**.
2. Type a name for the project, such as *Commerce platform*. If Archforge can't use a name, the
   field says why.
3. **Location** shows where the project goes: an Archforge folder in your Documents, unless you
   pick another with **Change…**.
4. Choose **Create project**.

The project opens in its own tab in the bar at the top. On disk it is a folder named after the
project, ending in `.archforge`.

## 5. Save it

Archforge writes every change to the project a moment after you make it, so you don't lose work
between saves. Saving keeps a *version* of the project: press ⌘S (Ctrl S), or on macOS choose
**File ▸ Save**.

Until you save, the status bar at the bottom says *Unsaved changes*. Afterwards it says
**Saved**. What versions are, and how to look back at them: [[Versions of your project]].

## 6. Close and come back

- Close a project with the **×** on its tab. If it has unsaved changes, Archforge asks whether to
  save them first.
- On Home, **Recent projects** lists the projects you opened, newest first. Choose one to open it
  again, with the diagrams and the view you left.

## Next

Start modelling your system: **[[Your first class diagram]]** for its classes, or
**[[Your first ER diagram]]** for its database. Both live in the project you just made, as two
aspects of the same system.

More on projects, saving and the workspace:
[Getting started](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/02-getting-started.md)
and [The workspace](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/03-workspace.md)
in the manual.
