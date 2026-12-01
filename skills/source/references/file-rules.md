# File rules

Apply these to every file you make. Fix format problems yourself; never ask them about format.

## Which template each file uses, and what feeds it

Section numbers are the interview's (`interview.md`); "3.2" is section 3, question 2. Every template repeats its "Fed by" line as a template note: use it, and leave it out of the finished file.

| File | Output name | Template | Fed by |
|---|---|---|---|
| 00 | `CLAUDE.md`, `AGENTS.md` or `00-ai-cmo-instructions.md` (by platform and agent; see "Phase 3, step 5" in `after-the-interview.md`) | `templates/00-agent-instructions.md` | 12 (how to work with me), plus a summary of 01-11 |
| 01 | `01-about-you.md` | `templates/01-about-you.md` | 2 Founder Story, 6.2 credentials, 8.1 |
| 02 | `02-business-and-offers.md` | `templates/02-business-and-offers.md` | 1, 4 Offers and Pricing, 7.1-7.4, 10.1 |
| 03 | `03-target-consumer.md` (B2C) or `03-ideal-customer-profile.md` (B2B) | `templates/03-target-consumer-or-icp.md` | 3 Target Consumer / ICP, 1.3 |
| 04 | `04-customer-language.md` | `templates/04-customer-language.md` | 3.15, 6.5, the research pass, every section's own words |
| 05 | `05-competitors-and-alternatives.md` | `templates/05-competitors-and-alternatives.md` | 5 Competitive Landscape, the research pass |
| 06 | `06-proof.md` | `templates/06-proof.md` | 6 Proof and Expertise, 1.4 |
| 07 | `07-brand-voice.md` | `templates/07-brand-voice.md` | 9 Brand Voice, 8 Point of View, 11.4-11.7 (the words), Phase 4 steps 1-2 |
| 08 | `08-positioning-and-key-messaging.md` | `templates/08-positioning-and-key-messaging.md` | 10 Key Messaging, 5, 6, 3, the research pass; drafted in Phase 3, signed off in Phase 4 step 3 |
| 09 | `09-content-and-channels.md` | `templates/09-content-and-channels.md` | 7 Goals, Growth and Channels, 8 Point of View |
| 10 | `10-decisions-and-learnings.md` | `templates/10-decisions-and-learnings.md` | 12.8, plus every call made in Phase 4 |
| 11 | `11-visual-identity.md` | `templates/11-visual-identity.md` | 11 Visual Identity, Phase 4 steps 4-5 |

Phase 4 also makes `brand/visual-audit.html` from `templates/visual-audit.html` (step 4) and, for a light refresh or full overhaul, `brand/design-brief.md` (step 5), plus `brand/style-board.html` on Codex or Claude Code in a terminal. Neither is part of a Source file, and neither are the working files `status.md`, `interview-notes.md` and `existing-materials.md`. The audit is the only HTML the skill makes. Fill every `{{...}}` placeholder, repeat each `REPEAT` block once per item, and remove the comments.

Keep every heading the template names. A section with nothing to fill goes to that file's open gaps, never filler.

## Lines Phase 4 fills

Files are made at the end of Phase 3, before Phase 4. Until Phase 4 is done:
- 08 carries `Status: DRAFT, for review in Phase 4` under "Last updated." Phase 4 step 3 removes it.
- 07's decisions on what's out there, how we persuade, and sample-critique rules say "Set in Phase 4." 11's chosen direction and anything that depends on it say "Chosen in Phase 4."
- Each of those is listed in the file's open gaps. Phase 4 step 6 clears them.

## Format (some AIs read files in small pieces, so every piece must stand alone)

- **Line 1:** `# NN Topic: Business name`. Under it: `Last updated:`, `Market:` (B2C or B2B), and `Read this when:` with the jobs the file serves.
- **Headings:** every `##` and `###` heading starts with the file's topic, then names its content: `## Brand voice: words we never use`, never `## Word bank`. Topics: the agent title for 00 ("AI CMO" for a first agent, or their words for a more specific one, like "Email marketer"), About, Business, Customer, Customer language, Competitors, Proof, Brand voice, Positioning, Content, Decisions, Visual identity.
- **Every file ends with** `## [Topic]: how you said it` (5-15 of their phrases, word for word), `## [Topic]: private, never in public copy` and `## [Topic]: open gaps`.
- `##` and `###` only, never deeper.
- **No pointing outside a section:** never "see above," "as mentioned," or "this" meaning something elsewhere. Name the thing; cross-references name file and section: "(06 Proof: testimonials)".
- **Sizes:** a section under about 300 words (split long ones into topic-prefixed `###` subsections); a table under about 15 rows, header kept (split by category); a file under about 10,000 characters; the main file under about 7,000 characters. If a file runs long, cut your wording before their words.
- Plain markdown only: no HTML, nothing that exists only in an image.
- Markers stay on the line they apply to.
- No interview section numbers in a finished file. They mean nothing to the AI that reads it later.

## Markers

- `[THIN]`: their words, kept, but still vague after two follow-ups. Never use it as a selling point.
- `[TO CONFIRM]`: unknown or unverified. Ask before using.
- `[NEEDS PROOF]`: a claim with no proof in 06. Never claim it as true; it never leads an ad or headline.

Every marker also appears in that file's open gaps. Don't use `[GENERIC]`; it's retired.

## Never invent

- No facts, prices, numbers, dates, testimonials, quotes, results or claims that didn't come from their answers, their materials or a sourced search result. Unknown means `[TO CONFIRM]`.
- Estimates stay labelled estimates, with their source. Pre-launch offers and pricing are marked PLANNED. A goal or forecast is never recorded as a result. A missing file is never filled in; the main file lists it "(not made yet)."

## Quotes

- Copy every quote exactly, typos and all. Cut a long one with "..." only if the meaning holds. Never stitch two quotes together. Never put a paraphrase in quote marks.
- Label every quote with where it came from:
  - **customer:** a real customer, plus the source (review, DM, email, call notes)
  - **tester:** someone who tried it before launch or free
  - **market language (not your customers):** found by search, with URL. Phrasing only, never a testimonial.
  - **as remembered by founder:** what they say customers say, never written down. Paraphrase, so no quote marks.
- Testimonials in 06 use only customer or tester quotes, with their permission (6.6): yes, ask first, inspiration only, or no. Never upgrade a permission. "Inspiration only" never appears in public copy.

## Private-facts check

Phase 3, step 3, before any file is made: list every name, family detail, health detail, revenue figure, sales or customer count, age, lost deal and story moment from the interview that isn't already marked public or private. Show it as one numbered list and ask them to answer in one go: may AIs use each in public copy, yes or no? Use their Founder Story answer about what's fair game (2.7) to pre-fill, and say so.

Every "no" goes in the `private, never in public copy` section of the file it belongs to. In 01, label each story moment public or private. The main file's private section holds the 5 most damaging items, plus the line "Every file's private section also applies," plus "Private means out of public copy, not out of your reasoning."

## Voice of the files

Instructions to the AI: plain. Examples and descriptions: their voice, their words and their customers' words first. Hyphens only. No hype words they didn't use.
