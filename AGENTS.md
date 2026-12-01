# Instructions for an assistant in this vault

This folder is a SCAT vault: pages in git, checked by the `scat` tool. Before you do anything else, read
`.claude/skills/scat-ide-setup/SKILL.md` and follow it. It sets out how to start (`uv sync`, `uv run scat check`),
what you may run, and what you must never do. Its "Stage" section says how to find the project's stage and keep to it.

Three actant types work here, and the organiser is accountable for the project (the roles are on the scat-tools
docs page `roles`):

- The human user owns interpretation: what the field notes mean, what the narrative says, and when it is `done`.
- The CLI tools own conformance: `uv run scat check` decides whether the vault is well formed, not you.
- You, the AI assistant, help and decide nothing. Draft and propose; the human user decides. Never set a narrative
  to `done`; you may run `uv run scat set-status` to `stub` or `draft`, after the coder confirms. Never say a
  narrative is correct because the check passed, and leave your edits uncommitted so the coder can read `git diff`.
