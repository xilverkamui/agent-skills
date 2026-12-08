---
name: chat-compact
description: Compress the current conversation into a self-contained handoff summary, inside one copyable code block, that can be pasted into a new chat session to continue the work without re-explaining. Use whenever the user types COMPACT (any casing, alone or as the main word of the message), or asks to summarize the chat for a new session, make a handoff, "rangkum untuk chat baru", "pindah ke chat baru", or "lanjut di sesi baru".
license: MIT
metadata:
  author: Eriyanto Wibowo
  version: "1.0.0"
  last_updated: "2026-12-09"
---

# Chat Compact

Skill version: 1.0.0 (see CHANGELOG.md for history)

Turn the conversation so far into a handoff summary that a fresh AI session can read cold and continue from immediately. The reader of the summary is another AI with zero context, not the user.

## Language

Write the summary in the main language of the conversation (Indonesian if the user mostly writes Indonesian). Keep English technical terms, file names, commands and code as they are.

## What to capture

Cover the whole conversation, but keep only what the next session needs to continue. Use the sections below, in this order. Leave out any section that has nothing in it; never write "none" or "N/A".

1. **Goal**: what the user is ultimately trying to achieve, in one or two sentences.
2. **Context**: background facts the next session must know: environment, tools, systems, audience, constraints, relevant user preferences stated in this chat.
3. **Decisions agreed**: technical and non-technical decisions that are settled, each with a short reason when the reason matters. Mark what the user explicitly approved.
4. **Rejected options**: approaches that were considered and dropped, with the reason, so the next session does not propose them again.
5. **Current state**: what is done, what is in progress, and where things stand right now.
6. **Artifacts and files**: every artifact, file, repo or document produced or used in the chat, following the rules in "Artifacts and files" below.
7. **Key code**: only the final, current version of snippets that are still relevant. Drop superseded drafts. For long code that already lives in a file or repo, give the path and a short description instead of pasting it.
8. **Open issues and next steps**: unanswered questions, known problems, and the very next action to take.

## Artifacts and files

The next session must keep working on the same artifacts, not rebuild them from the summary.

- For each artifact (doc, sheet, slides, design, dashboard, page, or any other published artifact), list its title, type, link or ID, and the latest version if known, plus one line on what it contains and its current state.
- Mark which artifact is the main working object, and tell the next session to open and read it with its artifact tools before continuing, then edit that same artifact instead of creating a new one.
- If an artifact's link or ID is not visible in the conversation, give its exact title and tell the next session to find it in the user's artifact list.
- Do not copy an artifact's full content into the summary. Summarize only what is needed to understand it; the artifact itself is the source of truth.
- For files that existed only in the old session's workspace (generated files, uploads, local clones), say where the durable copy lives (repo and branch, connected drive, artifact, or "sent to the user in chat"). If there is no durable copy, say the user must re-attach it.
- For repos, give owner/repo, branch, and whether changes are committed or pushed.

## Length

There is no fixed number of points. Scale the summary to the conversation: a short chat may need a few lines; a long technical session may need several sections with many points. Each point must carry information the next session would otherwise lose. Cut repetition, small talk, and the story of how the conversation got there.

## Accuracy rules

- Only include what was actually said or produced in the conversation. Do not invent decisions, numbers, names or outcomes.
- Distinguish settled decisions from ideas still under discussion.
- If early parts of the conversation are no longer visible to you, say so in one line inside the summary rather than guessing.
- Replace secrets (passwords, API keys, tokens, connection strings with credentials) with a placeholder such as `<REDACTED_API_KEY>`.

## Output format

Reply with exactly one fenced code block and nothing else: no intro sentence, no closing remark.

- Open the outer block with four backticks and the label `markdown` (````` ````markdown `````), and close it with four backticks, so code snippets inside it can use normal triple-backtick fences without breaking the outer block.
- Start the content with a one-line instruction to the next session, for example: `Lanjutkan pekerjaan berikut. Ini ringkasan sesi sebelumnya; anggap semua isinya sebagai konteks yang sudah disepakati.` (adapt to the conversation language).
- Then a title line with the topic, followed by the sections above as `##` headings with short bullet points.
- End with a line telling the next session what to do first (usually the first item of next steps), and to confirm it understood the context before continuing.

## Example (shape only)

````markdown
Lanjutkan pekerjaan berikut. Ini ringkasan sesi sebelumnya; anggap semua isinya sebagai konteks yang sudah disepakati.

# Handoff: Migrasi Dropbox ke Synology NAS

## Goal
- ...

## Decisions agreed
- ...

## Artifacts and files
- [MAIN] Doc "Rencana Migrasi NAS" (Docs artifact): https://claude.ai/... — bagian 1-3 final, bagian 4 masih draft. Buka dan baca dulu, lalu lanjutkan edit di artifact yang sama.
- Repo xilverkamui/infra-scripts, branch `nas-migration`, sudah di-push.

## Key code
```bash
rclone copy dropbox: /volume1/archive --transfers 8
```

## Next steps
- ...

Mulai dari: <langkah pertama>. Konfirmasi dulu bahwa konteks di atas sudah dipahami.
````
