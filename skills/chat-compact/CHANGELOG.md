# Changelog: chat-compact

Versioning follows the repository rules in [VERSIONING.md](https://github.com/xilverkamui/agent-skills/blob/main/VERSIONING.md).

## [1.0.0] - 2026-12-09

### Added
- First release: typing COMPACT produces a self-contained handoff summary of the conversation in one copyable code block, ready to paste into a new chat.
- Flexible length scaled to the conversation (no fixed bullet count), with sections for goal, context, decisions, rejected options, current state, artifacts, key code, and next steps.
- Artifacts from the old chat are listed with title, type, link and state; the main one is marked so the next session reads and keeps editing it instead of rebuilding. Workspace-only files point to their durable copy or ask the user to re-attach.
- Four-backtick outer fence so code snippets inside stay intact; secrets are redacted.
