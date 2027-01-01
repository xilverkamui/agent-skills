# Changelog: lnk-team-weekly

Versioning follows the repository rules in [VERSIONING.md](https://github.com/xilverkamui/agent-skills/blob/main/VERSIONING.md).

## [5.0.0] - 2027-01-01

### Changed
- The skill is now an entry point. The rules, structure, settings, style examples, and self-critique live in the user's private second brain, which is the single source of truth; the skill loads and follows them. The email itself is written the same way as in 4.2.0.
- The skill now needs access to the second brain. Without it, the skill says so and asks for the file instead of writing from older rules.
- Requests to change the weekly rules now go to the second brain, not to this skill.

### Removed
- The bundled rules and the references `style-examples.md` and `indonesian-ai-tells.md`, which moved to the second brain.

## [4.2.0] - 2026-12-12

### Added
- Humanizer pass between the first draft and the self-critique. When a humanizer skill is available, it runs on the email body only (never the subject line), using the manager's recent editions as the voice sample. Without it, the email is still written and the note after the email says so.
- New reference `references/indonesian-ai-tells.md`: Indonesian patterns that make a draft sound generated (contrast formulas, repeating closers, stock openers, bureaucratic wording, inflated praise, lists of three, connector habits, punctuation, translated-sounding phrasing), plus what to keep untouched.
- After the pass, the draft is checked against the original: facts, names, section order, headings, the bold principle line, greeting, and closing stay intact, and the manager's own voice wins over a rewrite that sounds flatter.

### Changed
- The final check in the self-critique now points to the full Indonesian list.

## [4.1.0] - 2026-12-05

### Added
- Optional Event / season section for a moment the manager wants to talk about with a message behind it (for example year-end leave planning). It sits between Updates and the Theme, is written as support rather than instructions, and keeps one-line actions in Reminder.
- Voice calibration: the skill also reads one or two editions before last week's and matches the manager's voice, flow, and typical length. Self-critique judges the draft against those editions, not only against the rules.
- Wins include at least one sentence of the manager's own reaction in first person.
- A one-sentence bridge when the email moves to an unrelated topic, instead of a forced link.
- Guidance for revisions: name the causes when a draft feels off, and when the user sends their own edit, say what is better in it and suggest only small fixes for repetition or clarity.
- New style examples: clipped vs. flowing sentences, section transitions, Event / season tone, theme headings and practice tips, Win reactions, and Mini Engagement framing.

### Changed
- "Sounding human, not AI" is now "Write like a person": positive guidance to write like the manager's recent editions, talk to the team rather than announce, let sentences flow, say it plainly, invite rather than instruct, and leave the writing a little uneven. The list of AI tells is shortened to a five-point final check inside the self-critique and is no longer a drafting guide.
- The self-critique dimension "Natural Indonesian" is now "Sounds human" and is judged by reading the draft as a team member would.
- Theme practice is written as prose by default; bullets only for parallel items, never as commands. Theme headings are invitations or outcomes. When an Event section covers a related topic, the two take different angles.
- Mini Engagement questions tie to the theme's main message and normalize the situation instead of putting individuals on the spot.
- Effort paragraphs for people's achievements invite readers to picture the challenge instead of asserting claims the input does not support.
- With three or more content sections, length aims for about 350–450 words; the manager's recent editions are the better guide when available.
- Small, natural grammatical looseness is acceptable, is not scored as a Polish defect, and is kept in the user's own edits.

## [4.0.0] - 2026-12-03

### Added
- Optional Theme of the Week section: a custom heading, the real situation behind it, what the principle looks like in daily work, one bold principle line, and one balancing sentence.
- Optional Reminder section for things the team must act on; an item is called recurring only when the user says so.
- The skill reads last week's edition through the mail connector (or a pasted copy) to rotate the Corners, avoid repeating the greeting, opening, hook and closing, keep continuity between themes, and reuse To, CC and BCC, taken from the Sent Items copy because a copy received through a group hides BCC. It also scans recent subject lines so themes do not repeat. If the edition cannot be read, the email is still written and a one-line note says so.
- Prefix, former names of the email, and a theme bank can come from the user's private context. With no theme given, the skill suggests candidates from the theme bank instead of picking one silently.
- A greeting line at the top of the body, varied from last week.
- A sixth self-critique dimension, Polish: no typos, duplicated sentences, split paragraphs, or wording repeated from last week.
- After the user approves the text, the skill offers once to create an Outlook draft with bold headings and the principle line, when a mail connector is available.
- Optional calendar context: recurring reminders from private context (such as a monthly form at the start of the month), confirmed holidays in the coming week, and at most one light mention of a commemorative day. Anything added is listed in the note after the email.
- The theme bank is optional; when a theme from it is used, the note reminds the user to mark it as used.

### Changed
- "Mini Corner" is now "Mini Engagement Corner"; older prompts that say "Mini Corner" or "Micro Engagement" still work. It is now a concrete question, ideally tied to the theme.
- Without flags, the Corners rotate based on last week's edition instead of being left out.
- Subject hooks are 2–5 words in English Title Case.
- Weekly Thought is one to three sentences and gives the theme's takeaway from a fresh angle, never a quote.
- Shoutouts can be for a team or a person; a shoutout for the same achievement as a win is folded into Wins.
- Updates may use a heading that names the content; "Win This Week" is used when there is only one win.
- Typical length is 200–450 words with a Theme section and 120–250 words without.
- The email is written so it is also safe for superiors in CC.

## [3.0.0] - 2026-11-28

### Changed
- The optional "Micro Engagement" section is now called "Mini Corner" (with 💬), matching the name in the writer's own style notes. The prompt flag is now "include Mini Corner"; older prompts that still say "Micro Engagement" are treated as the same section.

## [2.0.0] - 2026-11-28

### Changed
- The email body is now delivered in a single code block, with optional divider lines under the section headings, so it is easy to copy into Outlook.
- Wins that are achievements by people get one short, sincere appreciation paragraph that also acknowledges lower placings; thank-you is said once in the whole email.
- 1-on-1 Corner is connected to the week's content where natural.

### Fixed
- The skill no longer adds offers, promises, or "as usual" wording the user did not give.
- A collective label over a group of items must be true for every item.
- Month-end or payday context stays in the opening and is not repeated in the Weekly Thought.

## [1.0.0] - 2026-11-26

### Added
- Initial release: writes the weekly Friday team email from an IT manager to their team, in natural Bahasa Indonesia, from the manager's wins, updates, shoutouts, and next-week focus.
- Subject line `<prefix> | <hook>`; the prefix defaults to `Team Weekly` and can be overridden in the prompt.
- Optional sections (1-on-1 Corner, Micro Engagement) are included only when the user flags them, because the skill cannot see earlier editions. Pasting last week's edition helps avoid repeated openings and closings.
- Asks before writing when a shoutout, item, or term is unclear; never invents achievements, names, or events.
- Guidance for sounding human in Indonesian, with a list of common AI tells to avoid.
- Internal self-critique (accuracy, natural Indonesian, warmth, readability, structure); the email is delivered only when the lowest score is at least 9.5/10.
- `references/style-examples.md` with tone illustrations.
- Contains no organization-specific details; private team context can be supplied through Project instructions or knowledge.
