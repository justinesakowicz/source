# SOURCE: build your marketing source of truth

Your AI employee doesn't know your business. So every time you use it, it feels like it's meeting you for the first time, and you get the same generic output everyone else gets.

This is a free skill for Claude Code, Codex and Claude Cowork. It runs a long, structured interview about your business, your customer, your story, how you sound and how you look, then translates it into strategic marketing and branding documents: plain markdown files: your Source. Load those files into any AI you use, and your AI employee starts the job already knowing what a good Senior Brand Strategist would know after a month with you.

Built by Justine Sakowicz.

## What you get

About 60 to 90 minutes, in four phases, and at the end a folder of plain `.md` files any AI can read, plus a visual audit you can open right in the app and a design brief for your look:

| File | What's in it |
|---|---|
| 00 | The main instructions file for your agent: who it is, how you want it to work with you, which file to read for which job, and the hard rules. Your first agent is your **AI CMO**. Already have one? Name the new agent's job (email marketer, content strategist, anything) and 00 is written for that role. |
| 01 | About you: your story, background and why you do this |
| 02 | Business and offers: every offer, pricing and the thinking behind it, the one to push, what's coming next |
| 03 | Your target consumer or ideal customer profile: your segments ranked, and one real customer as the example |
| 04 | Customer language: the words your customers actually use |
| 05 | Competitors and the alternatives, including doing nothing |
| 06 | Proof: everything that backs you up, started in the interview and added to every time you get a new win, review or result |
| 07 | Brand voice, built from how you really talk and how you want your brand to sound |
| 08 | Positioning and key messaging: what your customers need to hear, in your brand voice |
| 09 | Content and channels, including your point of view and what you never talk about |
| 10 | Decisions and learnings, so your AI employee stops reopening settled calls |
| 11 | Visual identity: an audit of the look you have now, then either that look tidied into a system or a design brief you take to Claude Design (or any design tool) to make a new one, then bring back |

### What you get: the SOURCE structure

The marketing files map to six letters:

- **S, Story:** 01 About you
- **O, Offer:** 02 Business and offers
- **U, Understanding the customer:** 03 and 04
- **R, Reasons to choose you:** 06 Proof and 08 Positioning and key messaging
- **C, Competition:** 05
- **E, Examples:** 07 Brand voice and 09 Content

Plus 00 (your agent's instructions), 10 (decisions) and 11 (visual identity).

## How the interview works

- It runs in four phases. 1, Tell me about your business: the business, your story, the people you serve, your offers, competitors, proof, goals, your point of view, your brand voice and your key messages. 2, How your brand looks: what you have and what you love and hate about it. 3, Set up your AI employee: how you want to work together, then it makes your files. 4, Train your AI employee: in a fresh session, you see first drafts from your AI employee (samples, your positioning, a visual audit and a design brief) and react, and your picks update the files.
- Each section opens with a short note on what that part of marketing is and why it matters, then shows all its questions at once, numbered. You answer them in one go, by number. "Skip" is a fine answer.
- Where it can find the answer itself (your offers and prices on your website, say), it reads it and asks you to confirm instead.
- Talk, don't type. Typing makes you edit yourself into polite answers that sound like everyone else. Talking gets the real version. Wispr Flow works in any text box, including the Claude app. Use this link for a free month of Wispr Flow Pro: https://wisprflow.ai/r?JUSTINE137 [VERIFY: confirm the terms in her Flow app]. Your computer's built-in dictation works too.
- It asks follow-ups where an answer is thin, reads what real customers in your market say online (if your AI tool can search), then makes every file. Your positioning and key messages start as a draft you react to in Phase 4.
- It never invents facts, prices, quotes or results. Anything it doesn't know is marked `[TO CONFIRM]`.
- You can stop any time. It keeps notes as it goes, so you can pick up where you left off.
- Your agent's main file tells it to keep your Source current: when a price changes or a new kind of customer shows up, it names the files that need updating and offers the change. It asks before changing anything.

Handy to have open: your website or bio, your price list, your logo file, screenshots of your homepage, a few emails, posts and any ads, anything customers have said (reviews, DMs, emails) and a few things you've written.

## Install: the Claude desktop app

SOURCE runs in the **Code** tab of the Claude desktop app. No terminal needed.

1. Open the Claude desktop app and click the **Code** tab.
2. Click **+ New** in the sidebar (or press Cmd+N). In the row under the message box, pick any folder; your Desktop is fine for this step.
3. Copy this whole prompt, paste it into the message box and send it:

```
Please install the free SOURCE skill for me. Whenever you need my OK, keep it non-technical: tell me in one plain sentence what it does.

1. Download the SOURCE repository from GitHub: https://github.com/justinesakowicz/source. Put the download in a temporary folder, not in this folder.
2. Copy its skills/source folder to ~/.claude/skills/source on my computer, creating any folders that don't exist yet. If a skill called source is already there, stop and ask me before replacing it. Don't touch any other skill.
3. Check that ~/.claude/skills/source/SKILL.md is there, and tell me in one line that SOURCE is installed.
4. Then tell me how to start: make a folder on my Desktop called [My business] Source (I can do this myself), click + New in the sidebar, pick that folder in the row under the message box, set the mode to Accept edits, and say "build my Source" or type /source.

Only download from that GitHub address. Ask me before you run anything other than downloading, unzipping, making folders and copying files, and don't change any of my settings.
```

Claude downloads SOURCE and puts it where the app looks for skills. It asks your OK before it runs each step: read the one-line description, then approve. When it says SOURCE is installed, you're done with this session.

## Start the interview

1. Make a folder on your Desktop called **[Your business] Source** (in Finder: right-click the Desktop, then **New Folder**). Your answers and finished files will be saved there.
2. In the Code tab, click **+ New** (or press Cmd+N).
3. In the row under the message box, pick your **[Your business] Source** folder. Do this before your first message.
4. In the same row, set the mode to **Accept edits** (or press Cmd+Shift+M). This lets it save files and run simple file commands in this folder without asking. It still asks before anything else.
5. Say **build my Source**, or type `/source`.

The first thing it asks: is this your first marketing agent, or are you building a more specific one? Answer, and it takes it from there.

To share a file (your logo, a screenshot), drag it into the chat or use the **+** button by the message box. When it makes a page for you, like your visual audit, it gives you a path: click it to open the page right in the app.

## After the interview

At the end of Phase 3 it gives you a short prompt to paste into a new session: click **+ New**, pick the same folder, set Accept edits, and paste it. That starts Phase 4, where you train your AI employee. After that, just work with it: ask for something real, like an email sequence for your next offer. If anything comes back generic, find the file it should have used, look for lines marked `[THIN]` or `[TO CONFIRM]`, and firm those up first: say **update Source file** with its number (like "update Source file 04").

Stopped partway? Click **+ New**, pick the same folder and say **resume**. It picks up from `status.md`, a small file it keeps in your folder.

## Set guardrails (optional)

Your AI employee can act in any accounts you connect, like email or social, not only draft. Before it does, paste this into a new session in your Source folder:

```
Help me set guardrails for you before you work in my accounts.

1. List every tool and account you can reach right now (connectors, apps, plugins), and what each one lets you do.
2. Flag every action that can send, post, publish, reply, spend money, refund, change a price or delete something.
3. Look up how limits work on the platform we're using, from its official help pages. Tell me in plain words what I can control here: which actions can ask me first, which can be blocked, and what can't be limited at all. Link the pages.
4. Read the never-do list in my main file. For each flagged action, recommend allow, ask me first, or block, with one line on why.
5. Show me exactly what you'd change and where: a settings screen I click through myself, or a settings file you'd write. Change nothing until I say yes.
6. Then show me one limit working on something harmless, like a throwaway file. Never send, post or delete anything real to test it.
```

## Technical options

For people comfortable with a terminal, or using another tool.

### Claude Code plugin

In Claude Code, run these two commands:

```
/plugin marketplace add justinesakowicz/source
/plugin install source@source-skills
```

Then start a new session. Updates come through `/plugin` when this repo changes. Installed this way, the command is `/source:source`; "build my Source" works the same. [VERIFY: whether `/plugin` works when typed in the desktop app's Code tab.]

### Codex plugin

In a terminal, run these two commands:

```
codex plugin marketplace add justinesakowicz/source
codex plugin add source@source-skills
```

Then run `codex` inside your Source folder and say **build my Source**. Installed this way, the skill is listed as `source:source`. To get updates when this repo changes, run `codex plugin marketplace upgrade`. [VERIFY: whether `$source:source` starts it directly, and whether the upgrade also refreshes the installed plugin.]

### Copy the skill folder yourself

```
git clone https://github.com/justinesakowicz/source.git
mkdir -p ~/.claude/skills
cp -R source/skills/source ~/.claude/skills/
```

You should end up with `~/.claude/skills/source/SKILL.md`. On Windows, the folder is `C:\Users\[your name]\.claude\skills\`. [VERIFY] In a terminal, start it by running `claude` inside your Source folder.

### Codex, copying the folder yourself

```
git clone https://github.com/justinesakowicz/source.git
mkdir -p ~/.agents/skills
cp -R source/skills/source ~/.agents/skills/
```

You should end up with `~/.agents/skills/source/SKILL.md`. Codex usually picks up a new skill on its own; if it doesn't, restart it. Type `/skills` to check it's listed. To start, run `codex` inside your Source folder and say **build my Source**, or type `$source`.

Or ask Codex's built-in installer: `$skill-installer install https://github.com/justinesakowicz/source/tree/main/skills/source`. [VERIFY: the installer saves to `~/.codex/skills`; confirm current Codex still reads that folder.]

### Claude Cowork

Cowork uses the skills on your Claude account. Download this repo (green **Code** button, then **Download ZIP**), unzip it, and zip up just the `skills/source` folder. In the Claude desktop app, turn on code execution in **Settings > Capabilities**, then go to **Customize > Skills**, click **+**, then **Create skill > Upload a skill**, and choose your zip. [VERIFY: current menu path] Then start a Cowork task, add your **[Your business] Source** folder, and say "build my Source."
