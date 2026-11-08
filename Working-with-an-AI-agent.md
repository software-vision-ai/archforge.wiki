An AI agent can work on the model you have open, while you watch. You can ask Claude or Codex in
Archforge's own Chat panel: see **[[Set up Chat]]** and **[[Chat with an agent]]**. Or you can
connect the agent you already use, such as a coding assistant, from outside Archforge. This page
is about that, and about handing an agent work with Generate.

## How you and an agent share a model

- **Archforge holds the model.** It draws the diagrams, checks every change, keeps the history,
  and saves. It doesn't write code or text itself.
- **The agent does the writing.** It runs in Chat, or outside Archforge, in the tool you already
  use. It reads your model and makes the changes you ask for, or writes something from the model,
  such as the SQL that creates your database.
- **Every change shows at once.** The agent changes the model with the same commands you use, so
  Archforge checks its changes as it checks yours. You see each one on screen as it happens, and
  ⌘Z (Ctrl Z) takes back any of them.
- **You decide when an agent may connect.** An agent outside Archforge can reach it only when you
  start Archforge with agent access turned on, and only from your own computer. Chat reads your
  model only after you turn on **Let Chat use the model**, and changes it only where you allow
  changes.

Once an agent is connected, ask it in your own words, for example: *"Add a table Invoice to the
Shop schema, with an id key and a link to Order."* The table appears on your diagram as the agent
adds it.

## Hand an agent work with Generate

Generate prepares a request for an agent to write something from your model, such as SQL DDL for
a schema.

1. Select what it should start from: a schema, a table, a class or a diagram. Select nothing to use
   the open diagram.
2. Open **Generate…**: press ⇧⌘G (Ctrl Shift G), or on macOS choose **File ▸ Generate…**. A table's
   or a class's right-click menu also has it.
3. Choose the output, **SQL DDL** with its dialect, or **Documentation**. The dialog lists the
   skills that apply: your project's written conventions, such as how to name keys.
4. Choose **Copy request** and paste it to your agent.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-generate-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-generate-light.png" alt="The Generate dialog for the schema Shop schema: SQL DDL for PostgreSQL chosen as the output, the skills in effect for export, and the request text for the agent, with Close and Copy request buttons." width="100%">
</picture>

*Generate: what the request is from, the output, the skills that apply, and the request to copy to
your agent.*

The dialog itself changes nothing and generates nothing. The agent reads the model and the skills,
and answers in its own window. If you change the model after copying the request, the dialog says
so: copy it again, so that the agent reads the current model.

The dialog's last line says whether agent access is on. Without it, you can still copy the request,
but no agent can read the model.

## What you need to connect an agent

For now, agent access works on **macOS and Linux**, and connecting an agent takes Archforge's
command-line tool, `archforge-cli`. The macOS and Linux packages carry it beside Archforge; if you
build Archforge from its source code, build the tool too. You start Archforge with agent access on,
then tell your agent where to find Archforge.

[Working with an agent](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/07-agents.md)
in the manual has the steps and the commands, what the agent can read and change, and a small
example to try.

## Next

Ask Claude or Codex in Archforge: **[[Chat with an agent]]**. Back to [[Home]], or make a model for
the agent to work on:
**[[Your first ER diagram]]** or **[[Your first class diagram]]**.
