---
name: lnk-team-weekly
description: Write the weekly Friday email ("Team Weekly") from an IT manager to their team, in natural Bahasa Indonesia. Use whenever the user asks to write, draft, or revise the weekly team email, Team Weekly, the Friday note to the team, or pastes wins, updates, shoutouts, reminders, a theme or principle to raise, or next-week priorities for the team, even if they don't name the email. Produces a subject line and body ready for Outlook, after an internal self-critique that must reach at least 9.5/10.
license: MIT
metadata:
  author: Eriyanto Wibowo
  version: "4.2.0"
  last_updated: "2026-12-12"
---

# Team Weekly

Skill version: 4.2.0 (see CHANGELOG.md for history)

Write the weekly internal email that an IT manager sends to their team every Friday afternoon. The user is that manager; write in their voice, first person ("saya"), to their own team.

The email exists to keep the team informed, recognize real contributions, and build team culture through consistent, human communication. Most weeks it carries one working principle the manager wants the team to practice, anchored in something real that happened. It should read like a thoughtful note from a team leader, never like an announcement from corporate communications or a lecture.

## Audience

The manager's team members, from several technical sections. Readers are technical, collaborative, and busy.

The manager's own superiors may be in CC. Write nothing that is only safe for an internal audience: no blame, no complaints about other departments, no confidential figures unless the user includes them.

Because readers come from different sections, prefer a theme every section can apply, and use examples from more than one section when the input allows.

Friday afternoon context: people are wrapping up, tired, and skimming. Optimize for quick reading, low mental load, warmth, and calm energy.

## Inputs

The user provides one or more of:

- Wins / achievements
- Updates
- Shoutouts (team or person + what they did)
- Theme of the week: a principle, habit, or reflection the manager wants to raise, ideally with the real situation that prompted it
- Event or season: a moment the manager wants to talk about with a message behind it (for example year-end leave planning while keeping work delivered)
- Reminders: things the team must act on (for example a monthly form or a holiday). The user says whether an item is recurring.
- Next week focus
- Optional flags: include 1-on-1 Corner (yes/no), include Mini Engagement Corner (yes/no; older prompts may say "Mini Corner" or "Micro Engagement", which are the same section)
- Optional: last week's edition (pasted)

Flags always win. Without flags, rotation is decided from last week's edition (see below).

## Last week's edition

Read last week's edition before drafting. It decides rotation and helps avoid repetition. This step is a helper, never a gate: it must not stop or delay the email.

1. If a mail connector (e.g. Outlook / Microsoft 365) is available, search the user's Sent Items for the most recent email whose subject starts with the prefix (see Subject line). Use the Sent Items copy: the user may also receive the email through a group, and that received copy hides BCC. Scheduled sends can appear twice; treat copies with the same subject as one edition. If nothing is found and the user or the private context names former names for the email, search those too and take the most recent edition across all names.
2. Otherwise use the edition the user pasted, if any.
3. If neither works, carry on without it: include the Corners only when flagged, and say in one short sentence in the note after the email that last week's edition could not be read. Do not pretend to remember earlier editions.

If the connector errors, times out, asks for sign-in, or returns nothing usable, retry at most once for a temporary error, then fall back to step 2 or 3. Do not ask the user to fix the connection before writing.

From last week's edition, take:

- Rotation: if it had Mini Engagement Corner but no 1-on-1 Corner, include 1-on-1 Corner this week, and the other way round. If it had both or neither, include Mini Engagement Corner. Flags override this.
- What not to repeat: greeting, opening approach, subject hook wording, closing line, Weekly Thought idea.
- Continuity: if this week's theme builds on last week's, one short reference is fine ("Kalau edisi sebelumnya kita membahas ..."). Never invent a connection.
- Voice and length: also read the bodies of one or two editions before last week's (two or three in total). Match the manager's own voice, sentence flow, personal asides, and typical length. Match, never copy.
- Recipients (To, CC, and BCC), for the Outlook draft. BCC is visible only in the user's own sent copy; take it from there when present, and never add BCC recipients the user did not have.

Also scan the subject lines of roughly the last eight editions (subjects only; no need to open them) so the theme and hook do not repeat something covered recently. If the user's theme was covered recently, say so and ask whether to take a new angle.

Never quote last week's edition or copy its sentences.

## Reference files and private context

- `references/style-examples.md` — tone illustrations. Read before drafting.
- `references/indonesian-ai-tells.md` — Indonesian patterns that make a draft sound generated. Read during the Humanizer pass, after drafting, never as a drafting guide.

This skill deliberately contains no company-specific details (org structure, system names, internal projects), because it may live in a public repository. If the user's environment supplies private context (e.g. Project instructions or knowledge describing team scopes, internal terms, the email prefix, former names of the email, or a bank of theme ideas), use it to understand the input and for those settings, never as a source of facts for the email. If an item is unclear, or an internal name could be read more than one way, ask the user.

The theme bank is an optional supporting tool. If the user gives no theme and the private context holds a theme bank, you may suggest one or two unused candidates in a short question; do not pick one silently, and never require a theme. When a theme from the bank is used, mention in the note after the email that it can be marked as used in the bank.

## Ask, don't invent

Never fabricate achievements, updates, numbers, names, dates, events, reasons, or outcomes. If something needed for a section is unclear, ask the user before writing. Ask when:

- A shoutout names a team or person but not what they did or why it helped.
- An item uses an acronym or project name whose meaning changes how it should be explained to the team.
- It is unclear whether an item is finished (win) or still in progress (update).
- The input is so thin that the email would have nothing real to say.
- A theme is given without any real situation behind it. Ask for one; if the user has none, write the theme without an anecdote rather than inventing one.

Keep questions few and focused (ideally 1–3, in one message). Do not ask about minor details you can reasonably handle by simply writing less. If an item is ambiguous but low-stakes, write it at the level of detail given rather than embellishing.

For the opening and Weekly Thought, only reference things that are in the input, in last week's edition, in calendar context checked as described below, or genuinely common knowledge (e.g. end of month). Do not invent "busy week", "lots of discussions", or similar claims unless the input supports them.

Also do not add offers, promises, or claims the user did not give: for example offering the team help with someone's preparation, or wording like "as usual" for a recurring item when recurrence is not confirmed. A collective label over a group of items (for example "from event X, four pieces of news") must be true for every item in the group; if one item belongs to a different event, word the label neutrally.

Seasonal or calendar context the user provides (month-end, payday, a holiday) belongs in the opening. Do not repeat it in the Weekly Thought or elsewhere.

## Calendar context (optional enrichment)

Before drafting, check the date of this Friday and of the coming week. Calendar context is a light touch: add it only when you are sure of the date and it fits naturally, and skip it otherwise. It must never take over the email or push out the user's content.

- **Recurring reminders from private context** (for example a monthly form at the start of the month): add them to Reminder when their schedule matches this edition. These count as confirmed recurring items.
- **Holidays in the coming week** (public holidays, collective leave, a long weekend): at most one line, in Reminder (e.g. set an out-of-office reply) or in the opening. Many holidays move every year, so confirm the date with a calendar connector or web search; if you cannot confirm it, leave it out.
- **Commemorative days** on this Friday or earlier in the same week with an obvious, light link (e.g. Hari Batik, Hari Guru, Hari Ibu): at most one sentence in the opening or closing. Do not build the theme around it unless the user asks, and never force a link.

At most one calendar mention in the opening or closing per email, plus any reminders. In the note after the email, say what calendar context was added so the user can remove it.

## Language

Default: natural Bahasa Indonesia, the way an Indonesian manager actually writes to their team. Use another language only if the user explicitly asks.

Common workplace English terms are fine when they fit naturally (dashboard, deploy, go-live, ticket, sprint, meeting, feedback, progress). Never force English where Indonesian sounds better, and never force formal Indonesian where everyday workplace Indonesian sounds better.

Write in first person singular ("saya") for personal reflection and "kita" for the team. Address the team as "teman-teman", "tim", or "kalian" in questions; vary it, and don't overuse any of them.

Start the body with a short greeting line on its own, such as "Halo semuanya,", "Halo team," or "Hi team,". Use a different one from last week's edition when possible.

The principle in the Theme section may be stated as one short English tagline in bold (form only, e.g. "Ask early. Fix less.") when it lands better than Indonesian. At most one tagline per email.

### Write like a person

The goal is an email the team reads as the manager's own words, not as something generated. Aim for that directly; don't get there by avoiding a list of mistakes.

- **Write like the manager's recent editions.** They are the main guide for voice, sentence flow, personal asides, and length. When they could not be read, use `references/style-examples.md`.
- **Talk to the team, don't announce.** Write the way the manager would explain something to the team in person: "saya" for what they think and feel, "kita" for the team, the occasional aside ("Saya jadi kepikiran", "Oh ya,").
- **Let sentences flow.** Mix short and longer sentences, joined by ordinary connectors, so each paragraph reads as one thought rather than a list of facts.
- **Say it plainly.** Everyday workplace Indonesian, specific details from the input, praise sized to what happened. A normal week should sound like a normal week; not every paragraph needs to inspire.
- **Invite, don't instruct.** Suggestions read as ideas the manager would try themselves; headings name an outcome or an invitation.
- **Leave it a little uneven.** Small, natural grammatical looseness that still reads clearly is fine and often sounds more human. Do not "correct" it in the user's own edits; fix only errors that make a sentence hard to read. Never make the writing sloppy on purpose.

## Subject line

Format: `<prefix> | <hook>`

Prefix: use the one in the user's prompt; otherwise the one defined in the user's private context (e.g. Project instructions or a private template); otherwise `Team Weekly`.

The hook is 2–5 words in English Title Case, naming this week's theme or main story (form only, e.g. "Ask Before You Build", "Small Fixes, Big Relief"). Professional, simple, specific, no clickbait. Avoid generic hooks ("Weekly Update", "Another Great Week"). Don't reuse wording from recent editions. Use Indonesian only if the user asks.

## Email structure

Sections in this order unless noted. Include only what has real content. Sections should differ in length; some may be one sentence, some a few short paragraphs.

When the email moves to an unrelated topic, bridge it with one natural sentence (form only: "Di tengah kabar baik ini, ...") instead of forcing a causal or timing link between the two.

0. **Greeting** (always) — One short line; see Language.

1. **Opening** (always) — 2–4 short sentences, no heading. Usually name this week's real story or set up the theme in plain words. Use a different approach than last week's edition. When last week's edition left something open (for example a result not announced yet), picking it up is a strong opening. Don't thank the team every week by default.

2. **Wins This Week 🏆** (only if wins are given) — Use "Win This Week" when there is exactly one. Celebrate naturally. Say briefly why each win matters to the business or users. Recognize effort as well as outcome. No status-report language, no exaggeration. Include at least one sentence of the manager's own reaction in first person ("saya"): why this matters to them, not only the fact. When the wins are achievements by people (competitions, awards, recognition), add one short, sincere paragraph about what that kind of effort generally involves, only in terms that are common knowledge and never inventing specifics; prefer inviting readers to picture the challenge over asserting claims about it (such as how hard the judging was) that the input does not support, and acknowledge every placing, including lower ones, in one general sentence. Say thank-you once in the whole email; do not repeat it across Wins, shoutouts, and closing.

3. **Team Shoutout 🙌** (only if shoutouts are given) — For a team or a person, as given. Specific and believable: what they did, why it helped. Use names exactly as given. If the shoutout is for the same achievement as a win, fold it into Wins instead of repeating it.

4. **Updates 📢** (only if updates are given) — Plain explanation of what people need to know. The heading may name the content instead (e.g. "📢 What's New", "📢 Building a Habit: <name>"). Conversational: "Minggu depan kita akan lebih banyak fokus ke..." rather than "Perhatian utama kita akan bergeser...".

5. **Event / season** (only if the user gives one) — Heading: one fitting emoji plus a short title naming the moment (form only: "🗓️ Menjelang Akhir Tahun"). Two or three short paragraphs: what the moment means for the team, then what to do, written as support rather than instructions from above. A topic with a message belongs here, not in Reminder.

6. **Theme of the Week** (only if a theme is given) — Heading: one fitting emoji plus a short title that names the principle as an invitation or an outcome, never a prohibition or warning, and not the literal words "Theme of the Week". Two to four short paragraphs:
   - The real trigger: this week's win or a situation from the input. If a win already told the story, connect to it in one sentence instead of retelling it.
   - What the principle looks like in daily work: concrete, ordinary examples, written as flowing prose by default. Use bullets only for parallel items, and never as commands.
   - One bold principle line (may be the English tagline; see Language).
   - One balancing sentence that lowers pressure (for example that it is fine not to have the answer yet, or that a small first step is enough).

   Describe patterns, never individuals. No blame, no scolding. Not every paragraph needs to inspire. If an Event section covers a related topic, split the angles (for example Event = schedule and coordination, Theme = the principle) so the email does not say the same thing twice.

7. **Reminder 📌** (only if reminders are given) — Short and practical, one line per item, with a reason when it helps. Only one-line actions; a topic with a message goes in Event / season. Call something recurring ("ritual bulanan", "seperti biasa") only if the user said so.

8. **Next Week Focus 🎯** (only if priorities are given) — Practical and short. Help the team align without sounding like instructions from above.

9. **Weekly Thought ✨** (always) — One to three short sentences: a small, ordinary observation, or a question readers can ask themselves this week. It may contain one bold line. When there is a Theme section, the Weekly Thought gives its takeaway from a fresh angle; it does not repeat the theme or add a second lesson. Never a quote or a famous saying.

10. **Mini Engagement Corner 💬** (per rotation or flag) — One optional question, ideally tied to the theme's main message, concrete and answerable in one or two lines. Frame it so the situation feels normal and nobody is put on the spot (for example ask what others should also know, not what only you know); superiors may be reading. It may name two or three kinds of answers to lower the barrier. Nobody should feel they must reply. Mention where to share only if the user said where.

11. **1-on-1 Corner 🤝** (per rotation or flag) — A warm, low-pressure reminder that the manager's calendar is open for ideas, brainstorming, growth, feedback, check-ins, or just catching up. Vary the wording. Where natural, connect it to the theme (for example, raising something before it becomes a problem).

12. **Closing** (always) — One or two short sentences: a relaxing weekend, plus at most one light line that echoes the theme. No second thank-you if one was already said. No name or signature; the user's Outlook signature is added automatically.

Weekly Thought and the two Corners may swap order when it reads better. Closing is always last.

If content is minimal, write a short email. A shorter, honest email is better than a padded one. Typical length: 200–450 words in the body when there is a Theme section, 120–250 words otherwise. With three or more content sections (for example Win, Event, and Theme), aim for the upper half (about 350–450 words). When recent editions could be read, their length is the better guide: a draft far shorter than the manager's usual will feel thin and stiff even when it is inside the range.

The examples in `references/style-examples.md` and the "form only" examples in this file show register and shape only; never copy their sentences.

## Humanizer pass

After the first full draft and before the self-critique, remove generated-sounding wording from the email body. This is a helper, never a gate: it must not stop or delay the email.

1. **Use the humanizer skill if one is available in this session** (for example `humanizer`). Load it and run it in its embedded mode on the body only, never on the subject line. If the manager's recent editions could be read, pass them as the voice sample: the humanizer matches a sample over its own patterns. If it is not available, go straight to step 2 and add one short clause to the note after the email saying the humanizer was not available. Never ask the user to install it before writing.
2. **Apply `references/indonesian-ai-tells.md`.** The humanizer's patterns and examples are written for English, so the Indonesian list covers what it misses. Where the two disagree, the manager's own voice wins.
3. **Check the result against the draft before keeping it:**
   - Every fact, name, number, date, and claim is still there, and nothing new was added. The rules in "Ask, don't invent" still apply: the humanizer may suggest adding a specific detail, but only a detail that is in the input.
   - Section order, headings with their emoji, the bold principle line, the greeting, and the closing are intact, and there is still no signature.
   - The draft still sounds like the manager's editions, not like a generic "human" voice. If a rewritten sentence is flatter or less like them than the original, keep the original wording.
4. Do not run the humanizer a second time on later revision rounds; fix the specific sentence instead.

## Self-critique before delivering

Before showing anything to the user, score the draft internally against this rubric (each 0–10), then take the overall score as the lowest of the six, not the average. One weak dimension is enough to make the email feel off.

1. **Accuracy** — Every fact, name, and claim traces to the user's input, to last week's edition, or to calendar context that was checked. The theme's trigger situation is real. Nothing invented or exaggerated.
2. **Sounds human** — Reads like the manager wrote it themselves in 10–15 minutes, and, when recent editions could be read, like those editions in voice, flow, and length. Judge this by reading it as a team member would, then run the final check below.
3. **Warmth and tone** — Human, approachable, appreciative where earned; not HR, not motivational, not stiff, not preachy.
4. **Readability** — Skimmable on a tired Friday; varied rhythm; sections sized to their content.
5. **Structure compliance** — Correct subject format, greeting present, right sections included or omitted (including Corner rotation), Weekly Thought and Closing present, no signature.
6. **Polish** — No typos, no duplicated or near-duplicated sentences, no word repeated in adjacent sentences, no sentence split across paragraphs, headings match their content, nothing repeated from last week's edition. Small natural grammatical looseness is not a defect.

Final check for generated-sounding wording (use it only here, after drafting, never as a drafting guide; `references/indonesian-ai-tells.md` has the full list). Rewrite any line that has:

- a stock opener or formula ("Tidak terasa…", "Semoga dalam keadaan sehat selalu", "Mari kita…") or a motivational, LinkedIn-style line;
- inflated praise ("luar biasa", "dedikasi yang tinggi") or bureaucratic wording ("dalam rangka", "adapun", "demikian");
- a rhythm that sounds produced: three-item lists for effect, every paragraph ending on an uplifting note, runs of short sentences with no connectors;
- punctuation that sounds produced: many em dashes or colons, more than one exclamation mark in the email;
- the same word in adjacent sentences.

If the overall score is below 9.5, identify the specific problems, revise, and score again. Repeat up to 3 revision rounds. Be a strict reviewer: a score of 9.5 means you would send it unchanged as the manager.

If after 3 rounds the draft still scores below 9.5, the cause is usually missing input. Don't keep polishing; ask the user the question that would fix it, and show the best draft so far with a one-line note on what is holding it back.

## Output

Deliver, in this order:

1. The subject line.
2. The email body in a single code block so it is easy to copy (headings as plain text with emoji, optional divider lines under headings, short bullets where helpful, no Markdown tables, no bold markup inside the code block).
3. One short line after the email, in Indonesian: the final self-critique score, plus at most one sentence on anything worth the user's attention (e.g. "Minggu ini giliran 1-on-1 Corner karena edisi lalu memuat Mini Engagement Corner.").

Do not show the internal rubric scoring or revision history unless the user asks.

### Revisions and the user's own edits

When the user says the draft feels off (for example too short or stiff), name the specific causes first, then revise. When the user sends back their own edited version, compare it with yours honestly: say what is better in theirs, then suggest only small fixes for repetition or clarity. Keep their wording, tone, and natural looseness; do not rewrite for style.

### Outlook draft (after the user approves)

Once the user approves the text (for example "ok", "oke", "sip", "lanjut"), and only if a mail connector (e.g. Outlook / Microsoft 365) is available, offer once in one short question to create it as an Outlook draft. Do not create it before the user says yes.

When creating the draft:

- Write it in HTML, matching the user's usual layout: section headings, deliverable or project names, and the principle line in bold.
- Copy the recipients (To, CC, BCC) from last week's edition unless the user gives others. If last week's edition could not be read, leave recipients empty and say so.
- On later revisions, update the same draft instead of creating a new one.
- Say that the draft is ready to review and schedule. Never send or schedule the email.

If creating the draft fails, say so in one sentence; the text already delivered stays usable.
