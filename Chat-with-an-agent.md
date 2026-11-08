On this page you ask Claude or Codex about your model in Archforge's Chat panel, then let it make
a change and take that change back. You need Chat set up first: **[[Set up Chat]]**. Any project
with a class diagram works; the examples use the shop from **[[Your first class diagram]]**.

A project made with Archforge 0.12 or earlier moves to a newer format with its first question,
and Archforge 0.12 and earlier can't open it after that. If someone still opens it with an older
Archforge, copy the project's `.archforge` folder first.

## 1. Open the Chat panel

1. Open your project and its *Commerce* diagram.
2. In the narrow strip of icons on the right of the window, click the speech bubble at the top.

The Chat panel opens on the right. If it says *No agent set up yet*, choose **Configure agent**:
check that your default agent is set up and **Let Chat use the model** is on
(**[[Set up Chat]]**).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-chat-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-chat-light.png" alt="The Chat panel on the right of a class diagram: Ask about Commerce platform and what Chat does, chips for the project Commerce platform, the Commerce diagram and the selected class Order, the box Ask about this model… with the badge Claude · Sonnet, and Allow changes to the model turned off." width="100%">
</picture>

*The Chat panel, ready: the chips above the box, the agent's badge in it, and **Allow changes to
the model** below it.*

## 2. Ask about your model

1. Click *Order* on the diagram, so the agent knows what you mean.
2. Click the box at the foot of the panel, *Ask about this model…*.
3. Type *Which classes are on this diagram, and which have no description?*
4. Press Enter.

Under the agent's name, a row appears for each thing it reads, such as *Read diagram Commerce*.
Then its answer is written in. Nothing in your model changes: **Allow changes to the model** is
off, so the agent can only read.

The chips above the box, here your project, the *Commerce* diagram and *Order*, go with your
question. Click a chip's × if it shouldn't. A removed chip stays removed for this conversation,
also when you open it again later; to have every chip back, start a new conversation.

## 3. Let it make a change

1. Turn **Allow changes to the model** on, under the box.
2. Ask: *Give each class without a description a one-line description.*
3. Press Enter.

A row appears for each change, such as *Changed Customer* with *description* beside it, and your
model changes as you watch. To see a new description, select its class and open **Properties**, the
sliders icon in the strip on the right. A green card sums the changes up.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-chat-changes-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-chat-changes-light.png" alt="The Chat panel after a question that changed the model: a row per change, such as Changed Customer description, a green card 5 changes to the model with Undo this turn's changes, and the agent's reply below." width="100%">
</picture>

*Five changes from one question, as one step you can undo.*

## 4. Take the change back

Choose **Undo this turn’s changes** on the green card. Every change from that question is taken
back in one step; your own changes stay. The card then says the changes were undone.

⌘Z (Ctrl Z) works too: everything one question changed is one step of the project's undo history,
as long as nothing else changed the model while the agent answered.
If you changed the model yourself in the meantime, the card says its changes can no longer be
undone on their own; ⌘Z still takes them back step by step.

The agent's changes are changes to your model like your own: save them with ⌘S (Ctrl S), or
**Don't save** drops them.

Turn **Allow changes to the model** off when you only want answers. It is off again whenever you
open a conversation from **Conversations**, the one already shown included.

## 5. Come back to a conversation

Your conversations are kept in the project, so they travel with it.

1. Click the clock at the top of the panel, **Conversations**.
2. Click a conversation to open it again.

**New conversation**, the + beside the clock, starts another. To delete one, point at it in the list
and click its bin. A note at the bottom of the window offers **Undo** for a few seconds. A deleted
conversation stays in the project's saved history, so anyone with a copy of the project can still
find it there.

## What goes to the agent's company

Your question, the chips, the conversation so far, and everything the agent reads in your model go
to the agent's company, Anthropic or OpenAI, which runs the AI. The rows under the agent's name show
what it read. Your files, your other projects and your other conversations don't go. A question
that holds one of your saved API keys isn't sent at all.

The manual lists exactly what is sent:
[What is sent to the provider](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/07-agents.md#what-is-sent-to-the-provider).

## When something goes wrong

A card in the conversation says what happened and what to do:

- *Connection lost*: check your network, then choose **Send again**.
- *Not sent*: **Let Chat use the model** was turned off before your question went. Turn it on in
  Settings. If your question is back in the box, press Enter; otherwise choose **Send again** on
  its card.
- *Rate limited*: your plan or account has reached a limit. Wait a while, then choose **Send
  again**.
- *Not started yet*: the conversation's working files are still being cleared away, because a copy
  of the project open beside this one deleted it, or you just brought it back with **Undo**. Choose
  **Send again** in a moment.
- *Model not available*: your key or plan doesn't offer that model, or it is busy. With Claude,
  choose another model in the badge in the box, then **Send again**. Codex has no other model to
  choose: check your key or sign-in in Settings, or ask again later.
- *Key refused*, *No key saved*, *Sign-in expired* or *Program not found*: choose **Open
  Settings**, fix it there, then ask again.
- *No answer*: the agent stopped before answering. Choose **Send again**.

When the agent's company doesn't answer, the reply says so in an amber line, *No answer from
Claude's provider yet. Trying again…*, while the agent tries again for a while. If it gives up, one
of the cards above shows.

**Stop**, the square in place of the send arrow, ends a reply; what was written so far stays,
marked as stopped.

[When something goes wrong](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/07-agents.md#when-something-goes-wrong)
in the manual covers every card.

## Next

- Use an agent of your own from outside Archforge, or hand one work with Generate:
  **[[Working with an AI agent]]**.
- Look up a word: **[[Glossary and common questions]]**.
- Every option of Chat:
  [Chat](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/07-agents.md#chat)
  in the manual.
