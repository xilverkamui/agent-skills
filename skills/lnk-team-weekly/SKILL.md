---
name: lnk-team-weekly
description: Write the weekly Friday email ("TNT Weekly" / "Team Weekly") from an IT manager to their team, in natural Bahasa Indonesia, following the rules kept in the user's private second brain. Use whenever the user asks to write, draft, or revise the weekly team email, TNT Weekly, Team Weekly, the Friday note to the team, or pastes wins, updates, shoutouts, reminders, a theme or principle to raise, or next-week priorities for the team, even if they don't name the email. Also use when they ask where the weekly email rules live or want to change them.
license: MIT
metadata:
  author: Eriyanto Wibowo
  version: "5.0.0"
  last_updated: "2027-01-01"
---

# Team Weekly

Skill version: 5.0.0 (see CHANGELOG.md for history)

This skill is only an entry point. The source of truth for the weekly email (settings, rules, structure, self-critique, output format, Outlook draft) is the user's private second-brain repository. Nothing from it is copied here, because this skill is public and copies go stale.

## 1. Load the rules

Read both files in full before asking questions or drafting:

- `contexts/lnk/my-work/team-weekly.md`: settings, workflow, writing rules, structure, self-critique, output, Outlook draft
- `contexts/lnk/my-work/team-weekly-style.md`: style examples and signs of generated-sounding Indonesian

Look for them in this order and stop at the first that works:

1. A clone of the second brain already in this session. Pull the latest default branch first if that is safe.
2. The repository itself, through whatever GitHub access this session has. Its name is in the user's preferences or Project instructions.
3. The Project's knowledge or synced sources.

If the repository has an `AGENTS.md`, follow it.

## 2. Follow them

Carry out the workflow in `team-weekly.md` from start to finish. If this skill and those files disagree, the files win.

## 3. If the files cannot be read

Say so in one sentence and ask the user to connect the second brain or paste `team-weekly.md`. Do not write the email from memory, from an older version of this skill, or from guessed rules. If the user says to go ahead anyway, write it, and state that the rules were not applied.

## 4. Changing the rules

When the user wants a different tone, section, recipient, prefix, reminder, or theme, change the second-brain files, following that repository's own contribution rules. Change this skill only when the file locations or the loading steps change. Never copy second-brain content into this skill.

## Always

- Never invent facts, names, numbers, or events.
- Never send or schedule the email. At most, create a draft after the user says yes.
