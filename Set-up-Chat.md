Chat lets you ask Claude or Codex about your model, inside Archforge. This page sets it up, once.
It takes about ten minutes. Then try it on your model in **[[Chat with an agent]]**.

Chat works on **macOS and Linux**. On Windows it is not available yet; everything else in Archforge
works as usual.

## What you need

- **An agent's program** on your computer: `claude` for Claude, or `codex` for Codex. Archforge
  doesn't include them; you install the one you want (step 1).
- **An account with the agent's company**, which runs its AI model and charges for what you ask
  (step 2). Archforge itself is free and takes no part in that.
- **On Linux**, a running Secret Service, such as GNOME Keyring or KWallet, to keep an API key. A
  ChatGPT sign-in works without one.

## 1. Install the agent's program

The commands below need Node.js and npm. Run the one for the agent you want in a terminal:

| Agent | Command | Versions that work |
|---|---|---|
| Claude | `npm install -g @anthropic-ai/claude-code` | 2.1.286 or a later 2.x |
| Codex | `npm install -g @openai/codex` | 0.166.0 or a later 0.x |

Then, in Archforge:

1. Open **Settings**: click the round avatar at the right of the bar at the top, or press ⌘,
   (Ctrl ,).
2. Choose **AI Agents** on the left.
3. Look at the agent's card. If it says *Not found*, choose **Look again**.

The badge at the top right of the card then says *Found*, with the program's version, or *Not yet
tested with this version*, which works too: your version is newer than the one Archforge was tested
with.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-ai-agents-install-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-ai-agents-install-light.png" alt="Settings, AI Agents: the Claude card says Not found, with its install command, Look again and Installation guide; the Codex card says Found, with a saved API key." width="100%">
</picture>

*When a program is missing, its card shows the command to install it, **Look again** and the
maker's **Installation guide**.*

Opening this page sends nothing over the network. Archforge only looks on your computer.

## 2. Choose how you pay

Every question you ask goes to the agent's company, and your account there pays for it:

- **Claude** takes an **API key** from your Anthropic account, billed for what you use. A Claude
  subscription can't be used in Chat.
- **Codex** takes either your **ChatGPT** account, using the Codex use your plan includes, or an
  **API key** from your OpenAI account, billed for what you use.

## 3. Add the key, or sign in

**Claude:**

1. Create an API key in your Anthropic account, and copy it.
2. On the Claude card, paste it under **API key**.
3. Choose **Save key**.

**Codex with ChatGPT:**

1. On the Codex card, under **Sign-in**, choose **Sign in with ChatGPT**.
2. Choose **Sign in…**. Your browser opens.
3. Sign in there. The card then says *Signed in as*, with your email and plan.

No browser on this computer? Choose **No browser on this computer? Sign in with a device code.**
instead of step 2. The card shows a code and, under it, the sign-in page's address. On a phone or
another computer, open that address (type it, or copy it with the icon beside it) and enter the
code.

**Codex with an API key:**

1. Create an API key in your OpenAI account, and copy it.
2. On the Codex card, under **Sign-in**, choose **API key**.
3. Paste the key and choose **Save key**.

### Where your key goes

Archforge keeps your API keys in your system's secure store, the macOS Keychain or the Secret
Service on Linux, and nowhere else: never in a project, never in a file of its own. Afterwards it
shows only the key's last four characters.

A ChatGPT sign-in is kept by the codex program itself, in its own files in Archforge's private
settings folder, on macOS and Linux alike. Other users of your computer can't open that folder. The
sign-in never goes in the Keychain or the Secret Service, so **Sign in with ChatGPT** works on
Linux without a Secret Service too. It's an ordinary file, though: programs you run can read it,
and backups of your home folder include it. **Sign out** removes it.

## 4. Choose the default agent

At the top of the page, set **Default agent** to the agent you set up.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-ai-agents-dark.png">
  <img src="https://github.com/software-vision-ai/archforge/releases/latest/download/screenshot-guide-ai-agents-light.png" alt="Settings, AI Agents: Default agent Claude; the Claude card with a saved API key ending in 4F2a and the model Sonnet; the Codex card signed in with ChatGPT." width="100%">
</picture>

*Both agents set up.*

Chat is ready as soon as the default agent is: its program is found, and a key is saved or it is
signed in. A conversation reads the model of the project you have open, but can't change anything
until you allow it in that conversation. While a conversation uses the model, the status bar at the
bottom right says *Chat is using the model*; otherwise it says *Agent access off*.

## 5. Check that it works

At the bottom of the page:

- **Check connection** looks again for the programs, their versions, your keys and who Codex is
  signed in as. It's free and sends nothing.
- **Send test message** sends one short message, *Reply with the single word OK.*, to the default
  agent's company. It uses a little of your plan or credit. The page then says the agent answered,
  or why not.

If the test fails because the key was refused, the card says so: replace the key with a valid one.

## Next

- Ask your first question: **[[Chat with an agent]]**.
- Every option, and what exactly is sent:
  [Setting up AI agents for Chat](https://github.com/software-vision-ai/archforge/blob/main/docs/manual/07-agents.md#setting-up-ai-agents-for-chat)
  in the manual.
