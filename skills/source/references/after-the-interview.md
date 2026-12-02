# After the interview

Two parts. **Phase 2, steps 1-6** run right after section 11, in the same session. **Phase 3, steps 1-4** run in a fresh session that starts from the hand-off prompt. After every step, rewrite `status.md` with the step's name ("Last done: Phase 2, step 2, research pass") and what's next. In Phase 2, also append the step's results to `interview-notes.md`.

Question references read section.question, as in `interview.md`: "5.1" is section 5, question 1.

# Phase 2, after section 11

## Phase 2, step 1: Follow-up pass

Reread every answer and material from Phases 1-2. Find what is thin (a category, or an adjective with nothing behind it), contradictory, at odds with their materials ("Your site says X. Your customer said Y. Which is closer to why people buy?"), or missing but needed for a file (the goal number, a price, B2B or B2C).

Pick up to 12 that would steer future marketing most. Show them numbered, most important first, grouped by section; they answer in one go. Every follow-up obeys "Dig deeper, never redirect" in `interview.md`. One short second round is allowed for what's still thin. After that, keep their words and mark the line `[THIN]`.

## Phase 2, step 2: Research pass

One line on why: "Next I'll read your competitors' homepages and pricing pages, so your AI employee knows what everyone else claims and charges, and can say what only you can."

Then show only the lines for their platform (11.11):
- **Claude app:** click + by the message box and turn on Web search. No such option? Claude searches on its own. Say "go."
- **ChatGPT:** open the tools menu by the message box (or type /) and choose Search. Say "go."
- **Claude Cowork or Code:** search works when asked. Say "go."
- **Codex:** search may be off by default. Restart with `codex --search` in the same folder and say resume. Or say "skip."
- **Anything else:** turn on web search or browsing if it has it, then "go." None? "Skip."

If search fails or they skip, mark the gaps `[TO CONFIRM]` and move on.

**What to read:** for each competitor they named (5.2), and up to two alternatives (5.3) that have a website: the homepage and the pricing page. Nothing else: no review sites, forums or social media; they block automated reading and what comes back is other businesses' customers.

**Per competitor, record:** the homepage headline word for word, the main promise in a line, who it targets, the price closest to their main offer (or `[PRICING NOT PUBLIC]`), and what's included at that price. Never invent a headline, URL or price. If a site won't load, say so and name it; they can paste the page text themselves.

Then show, numbered, in one message: each competitor's headline and price, the claims two or more competitors make in near-identical words, and anything no one claims. Ask, answered in one go: "Which of these claims do you make too? Where are you priced differently, and why? What can you say that none of them can?" This is information for them, never a verdict on their answers. Their answers feed 05 and 08.

**Customer words, only if thin.** Count the real customer quotes from sections 3 and 6. Fewer than 8: ask once, "Paste five reviews, comments or messages from customers, yours or a competitor's, word for word. They give your AI employee the words customers actually use." Add them to 04, labelled with where they came from ("competitor review, not your customer" when it is). Enough quotes, or they skip: move on.

## Phase 2, step 3: Private-facts check

Run the private-facts check in `file-rules.md` before any file is written.

## Phase 2, step 4: Write the files

Load `file-rules.md`. Write each file from its template, 01 to 10, then 00 last, since it summarizes the rest. Every template carries a "Fed by" note naming the sections it draws on.

**08 Positioning & Key Messaging is a DRAFT.** Write it in their voice, with customer words where they fit, using April Dunford's structure:
1. What they'd do instead (5.3-5.4, ranked by what they lose to most)
2. What they have that those alternatives don't
3. Why that matters to the customer, in customer words
4. Who cares most, and who they're happy to lose (3.3-3.4)
5. The frame: the category or comparison a buyer should put them in (5.1), and what a buyer would search for

Add a one-paragraph positioning statement; three core message options under 12 words (one built on their billboard message, 10.4, and the others on their strongest attribute, the customer's pain, or the after); three pillars (message, proof from section 6, customer words); the key messages (from 10.1-10.3: what the customer needs to hear and believe, and what they need to stop believing, each said in their brand voice, with its proof or `[NEEDS PROOF]`); and a one-liner, 25-word and 50-word description. Every line comes from their answers or research; name the section it came from in your notes, not in the file. Set `Status: DRAFT, for review in Phase 3` under "Last updated."

**07 Brand voice** is written from Phase 1. Its decisions on what's out there and its sample-critique rules are set in Phase 3: write "Set in Phase 3" under those headings and list both in its open gaps.

06 Proof starts its "added" log today: one dated line per item, so later additions sit under it.

**If they brought existing Source files** (see "First or next agent" in SKILL.md):
- A file already in this format (same number and headings): update it in place. Keep every existing line word for word, add what the interview found, fill its open gaps, update "Last updated."
- A file in another format: make the new file from the template, carrying their content over word for word, and leave the original untouched.
- A file the interview added nothing to: leave it alone and say so in the hand-off.

## Phase 2, step 5: Platform fit

1. If search works, look up the current limits for their platform (11.11): instruction field characters, files per project, whether files are read whole or searched in pieces, and the AGENTS.md size limit. Platform help pages first. Report what you found, with sources.
2. Can't verify? Use these defaults and say they may have changed: ChatGPT Projects, instructions about 8,000 characters, a Free project holds 5 files, files searched in pieces. Claude Projects, files read whole until the project gets large; keep it to 12 files or fewer. Codex, AGENTS.md up to 32 KiB total. Claude Code and Cowork, whole files when the main file says to.
3. Main file longer than the instruction field? Also make a **core version** that fits: who you are, how to work with me, the business in six lines, the routing table with "Before you show me any copy," and the hard rules. They paste the core version into the instructions and upload the full main file too.
4. **File cap.** If the platform holds fewer files than they have, make one combined file, `[business]-ai-cmo-all-files.md`: every file whole, in order, each starting with its own `# NN Topic: Business name` line, headings unchanged.

**Main file name:** Claude Cowork or Code: `CLAUDE.md`. Codex or another agent tool: `AGENTS.md`. Anywhere else: `00-ai-cmo-instructions.md`, or `00-[agent-title]-instructions.md` for a more specific agent (like `00-email-marketer-instructions.md`).

**A main file already exists** for another agent in that folder: never overwrite it. Ask one question: give this agent its own folder (with the Source files copied in), or save it as `00-[agent-title]-instructions.md` beside the first one, to load when they want this agent.

## Phase 2, step 6: The hand-off to Phase 3

If you can write files (Cowork, Claude Code, Codex), save every file in their "[Business] Source" folder, and rewrite `status.md` with `Phase 2: complete. Files written: [list]. Next: Phase 3, step 1.` Otherwise give each file as a download, or one code block per file with its name above it, and give `status.md` and `existing-materials.md` the same way.

Then say this, filled in, and stop:

"Your Source is built. Your AI employee is any new session you open in this folder: it reads your main file first, then the Source files each job needs.

Start a new session in this same folder and paste this:

```
Start Phase 3 of my SOURCE interview: train my AI employee. My Source files are in this folder.
```

If it doesn't pick up, type the same command you used to start the interview, then paste it again.

Starting fresh means your AI employee meets you with your Source already loaded, the way it will every day from now on. Rather keep going here? Say "keep going" and we'll do Phase 3 in this session."

Fill "Start a new session in this same folder" for their platform:
- **Claude Code:** "Click + New in the sidebar (or press Cmd+N), pick this same [Business] Source folder in the row under the message box, set the mode to Accept edits" (no closing period; the sentence continues "and paste this:")
- **Codex:** "Close this session, open a new one in your [Business] Source folder (type `codex` there)" (no closing period)
- **Cowork:** "Start a new task and add your [Business] Source folder" (no closing period)
- **[Chat apps: in the first paragraph, "any new session you open in this folder" becomes "any new chat in your project." "Put your files in a project, or have them ready to attach. Start a new chat there, attach status.md, existing-materials.md and any files the project doesn't hold, and paste this." In the prompt, "are in this folder" becomes "are attached."]**

"Keep going": start Phase 3 below, in this session, from step 1.

# Phase 3: Train your AI employee

Runs in a fresh session started from the hand-off prompt (or right after the hand-off, if they said "keep going").

## Phase 3, step 0: Load and announce

1. Read `status.md` and every Source file (00-10). Nothing else: not `interview-notes.md` (everything Phase 3 needs is in the Source), not `existing-materials.md` until step 1. [Chat apps: read what they attached; if Source files or `status.md` are missing, ask for them once.] If `status.md` shows Phase 2 isn't complete, follow "Resume" below instead. If it shows Phase 3 steps already done, start at the next one and say so in one line.
2. You are their AI employee now. Their main file (00) is your brief, including its "which files to read for which job" table. Talk to them the way 00's "how to work with me" says.
3. Never restart the interview or re-ask anything already in their files.

Say this, and nothing longer, then go straight into step 1:

"Phase 3 of 3: train your AI employee. Up to now you've been talking. From here, your AI employee shows you its first drafts and you react: pick, correct, point at the exact words. Think of it as training, not the finished job. Four steps, and every reaction updates your Source."

## Phase 3, step 1: What you said vs what's out there

Read `existing-materials.md`: the text of their site, bio, emails, posts and ads.

Compare it with the rules and choices in their Source. Look only for real contradictions: a word in 07's "words we never use" that their site uses ("You said never say 'passion.' Your homepage says it twice."), a term from 07's "words we always use" their materials skip or spell another way, a mechanics pick in 07 their materials break (Oxford comma, contractions, I or we, exclamation points, emoji, headline case), a 07 scale their copy clearly doesn't match, a claim 02 or 06 says never to make that appears, or an offer or price that differs from 02.

Never compare how they talk in their dictated answers with their branding. Spoken answers ramble and carry no punctuation; they are not a voice sample.

Say this first: "Before your AI employee makes anything, here's where what you told me and what's already out there disagree. Pick which one wins for each." Show up to 10, numbered, most important first: "You said X. Your [site / bio / email] says Y." They answer in one go. Say once: "Either is fine. It's your call." No materials at all, or nothing contradicts: say so in one line and skip to the word list.

In the same message, list 10-15 words and phrases people most often spot as AI-written, plus long dashes, and ask which to ban. Ban only what they confirm.

Their picks go into 07 ("Brand voice: decisions on what's out there" and "Brand voice: words we never use").

## Phase 3, step 2: Sample executions

Make four versions of one website section for the offer they want to push (02): a headline, 2-3 lines and the same call to action. Use their files, their step 1 picks and the draft core message in 08. All four are in their voice and lead with what the customer gets, in the customer's words from 04. They differ in one thing only, the persuasion principle each one leads with:
- **A customer's story:** one real customer's moment, from 04 or 06.
- **Exact details:** specific numbers, steps and times, plus the founder's credentials, from 01, 02 and 06.
- **The after:** a concrete picture of the customer's life once the problem is solved.
- **What you'd lose:** what staying stuck costs them.

Shuffle the order and label them A, B, C and D. Never name the principles before the reveal. Use only real facts. If no customer story has consent to use, or 06 has no real numbers, swap that version for one that speaks to who the customer is, and say nothing about the swap until the reveal.

Ask: "Here are four versions of your homepage section for [offer]. All four are in your voice. Which is closest to what you'd put on your site? Then point at the exact words: what feels right, what feels off."

When the critique is vague ("too salesy," "not me"), ask which word, which sentence, what they'd say instead; two follow-ups at most.

**The reveal.** In plain words, name what their favorite and the lines they liked have in common, and what they passed over. Never use framework or author names. Then ask once: "Was it that, or the wording?" If it was the wording, it goes into their voice rules and the ranking stays open. For example: "Your favorites lead with a picture of life after, and with a real person's story. You passed over the numbers and the 'what you'd lose' version. Was it that, or the wording?"

**One channel check.** Then make one sample for their top priority channel from section 7 (graded working or sustainable in 7.8; pre-launch, planned in 7.7), in that channel's format, leading with their top-ranked principle. For example: email, a short email; Instagram or TikTok, a caption with its opening line; LinkedIn, a short post; events, a sign line and a 30-second intro; SEO, a page title and opening paragraph; referrals, a referral ask message. Ask what feels off and what feels right, with the same follow-up rule.

Turn every critique into a rule ("Never open with a question") and show the rules for a yes. Their rewrites become approved samples.

The ranking goes into 07 ("Brand voice: how we persuade"): lead with, then, use lightly, avoid, each with the words that settled it. Mark it as their taste from Phase 3, to retest once real results come in. Rules go into 07 ("Brand voice: what the sample critique taught us"); approved samples into 07 ("Brand voice: on-voice samples").

## Phase 3, step 3: Positioning and key messaging drafts

Show 08's draft numbered: the positioning, the three core message options, the pillars, the key messages and the descriptions. Ask, in one go: "React by number: yes, no, or closer, and what's off. Which core message goes on a billboard? Anything you'd be embarrassed to say to a customer's face?"

Revise from their reaction. Their words win, even over a tighter draft. Never cut an attribute they insist on; mark it `[NEEDS PROOF]` if unproven. Record rejected options and why under `Positioning: options considered and rejected`. A second round only if they ask. When they're happy, remove the DRAFT status line from 08.

## Phase 3, step 4: Update the files and hand over

Every pick updates its file: 07 (steps 1-2), 08 (step 3), and 10 (one dated line under "Decisions: settled, do not reopen" for each call they made in this phase). If 00 summarizes anything that changed (the core message, what's live), update those lines too. Update each file's "Last updated." Clear the "Set in Phase 3" lines and their open gaps. [Chat apps: give the updated files as downloads, or one code block each.]

Rewrite `status.md` with `Phase 3: complete.`

Then say (drop the first sentence if the files are already saved in the folder):

"Make a folder called [Business] Source and put these in it (or upload them all to a project). From here, just work with your AI employee: ask for something real, like an email sequence for your next offer. If anything comes back generic, find the file it should have used, look for lines marked [THIN] or [TO CONFIRM], and firm those up first.

Your Source is meant to change as the business does. Your AI employee will offer to update it when something shifts, like a new price or a new kind of customer, and it asks before changing anything. 06 Proof is the one to keep feeding: every new review, result or win goes in, with the date.

Before your AI employee works in any accounts you've connected, set its guardrails: the prompt is in the SOURCE README, the page you installed this from.

Things you can say any time:
- "Update Source file" with its number, to rework one file.
- "Add a segment," to profile another kind of customer in full.
- "Change my never-do list," to add or remove something your AI employee must never do. It updates the rule in your main file, then shows you what changed.
- "Change how you work with me," for feedback style, detail, hours or anything else from the last section of the interview.

What you've got, by letter (SOURCE):
- S, Story: 01 About you
- O, Offer: 02 Business & offers
- U, Understanding the customer: 03 and 04
- R, Reasons to choose you: 06 Proof and 08 Positioning & key messaging
- C, Competition: 05
- E, Examples: 07 Brand voice and 09 Content
Plus your AI employee's main file (00) and your decisions log (10)."

For a more specific agent, swap "an email sequence for your next offer" for a first request that fits its job.

Stop there.

# Other modes

## Update mode

Triggered by "update Source file" (or "update brain file") with a file number, like "update Source file 04," or an attached Source file plus "update."
1. Read the file. If they gave only a number and you can read their "[Business] Source" folder, open the file with that number there; otherwise ask them to attach it.
2. List its `[THIN]`, `[TO CONFIRM]` and `[NEEDS PROOF]` lines, its open gaps, and anything they say is wrong or generic, as numbered questions answered in one go. Dig deeper, never redirect; two follow-ups per item.
3. Rewrite it from the same template, keeping every other line word for word. Update "Last updated." Run the private-facts check on new material only.
4. If the change touches the main file (pricing, main offer, goal, a hard rule) or other files (see "keeping your Source current" in the main file), name the lines to update there and offer to change them.
5. For 06 Proof, add new items to its "added" log with today's date; never rewrite or remove older entries.

## Add a segment

Triggered by "add a segment." Ask which kind of customer, propose a short clean name for a yes (as after section 3, screen 1), then show section 3, screen 2 for that segment, in one go, without question 16. Add the answers to 03 as a full profile for that segment, keep the top segment first, and update 04 with any new customer words. Ask whether this segment changes what marketing focuses on first; if it does, offer to update 00, 08 and 09.

## Change my never-do list, change how you work with me

Triggered by those phrases, in any session. Show the current lines from 00 ("how to work with me" or the never-do line in "hard rules"), ask what to add, remove or change, and show the new lines for a yes. Log the change in 10 with today's date.

## Resume

Triggered by "resume" with `status.md` attached, pasted or in their folder, or when a session starts in a folder whose `status.md` shows an unfinished phase.
1. Read `status.md` and find the last thing done. Every screen of answers, and every Phase 2 and Phase 3 step, counts as its own checkpoint.
2. Say one line: "Picking up at [section or step]." Don't re-ask anything already answered.
3. Continue as if the conversation never broke. Still in Phases 1-2: also read `interview-notes.md`, since Phase 2 builds the files from it. Picking up inside Phase 3: do the reading in Phase 3 step 0 (skip its announcement), then the next unfinished step. `status.md` shows "Phase 2: complete" and no Phase 3 steps: start Phase 3 at step 0.

No `status.md`? Ask them to attach it, with `interview-notes.md` if they're still in Phases 1-2. If they never had them, ask which section or step they reached and start there.
