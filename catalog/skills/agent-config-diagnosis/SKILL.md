---
name: agent-config-diagnosis
description: Find out why a skill, tool, rule or habit your agent had yesterday is gone today, after moving to another agent, app, computer or session. Traces it to the layer responsible, then proves one small fix.
trigger: A skill, MCP tool, instruction file or expected behaviour went missing or changed after moving to a different agent, app, machine or session.
---

# Agent config diagnosis

Something worked in one place and does not work in another. Work out which layer dropped it, fix only that layer, and prove the fix with the request that failed.

Inspired by Theo Browne's explanation of harnesses, https://t3.gg/blog/post/what-is-a-harness, and by the skill collection at https://github.com/kriss-spy/digital-theo. This is an independent text; nothing was copied from either.

## 1. Write down what moved

Put the working and the broken setup side by side. Fill each cell from a command or a file, not from memory, and write "unknown" where you cannot.

| Layer | Question | Works | Broken |
| --- | --- | --- | --- |
| Model | Which model and reasoning level? | | |
| Agent | Which program calls the tools, and which release? | | |
| App | What do you type into: terminal, editor, desktop app, web page? | | |
| Host | Which computer or container runs the commands? | | |
| Folder | Which directory did the session start in? | | |
| Session | Started before or after the last config change? | | |

Rows that match are unlikely suspects. Rows that differ are your list. If only one row differs, start there.

Do not guess the agent from the app's logo. An editor can run its own agent, or start one you also use in the terminal. Ask the session to run `pwd` and `hostname`, and look at which process is running.

## 2. Ask the agent what it loaded

A file in the right folder proves nothing until the agent lists it. Start with the agent's own report:

| Missing | Claude Code | Codex |
| --- | --- | --- |
| Skill | `/skills` | `/skills` |
| MCP tool | `/mcp` | `/mcp`, or `codex mcp list` in a shell |
| Instructions | `/context`, `/memory` | Ask it to list the instruction files it loaded |
| Setting | `/status`, `claude doctor` | Read `~/.codex/config.toml` and the project's `.codex/config.toml` |

These were checked against the official docs in December 2026. For another agent or a newer release, look the command up in its docs instead of assuming it exists.

The answer splits the search in two:

- **Not listed:** a loading problem. Go to step 3.
- **Listed, but ignored:** loading is fine. Look for a second rule that contradicts it, a description too vague to match the request, or an instruction file so long that the rule gets lost. Fix the wording, not the install.

## 3. Check the usual gaps

- **Different folders.** Claude Code reads skills from `.claude/skills/` in the project and in your home folder. Codex reads `.agents/skills/` in both. A skill installed for one is invisible to the other.
- **Different instruction files.** Claude Code reads `CLAUDE.md`, Codex reads `AGENTS.md`. In Codex, an `AGENTS.override.md` replaces the `AGENTS.md` beside it.
- **Personal, not shared.** Anything in your home folder stays on that computer. A cloud session, container or SSH host sees only what is committed to the repo or installed there.
- **Wrong starting folder.** Project config is found from the directory the session started in. Opening the parent folder, or another clone, can hide it.
- **Same name twice.** A personal skill can win over the project's skill of the same name, so the old copy runs.
- **Waiting for approval.** Project MCP servers and project config may stay off until you trust or approve them.
- **Stale session.** Some changes load live and others need a restart. Try a new session before editing anything.
- **Missing program.** The config arrived but the command it starts is not installed on that host, or is not on its `PATH`.

If this project was set up with `oac`, run `oac doctor` to see which generated files are missing or out of date.

## 4. Prove it before you fix it

Say the suspected cause in one sentence, with a result that would show it is wrong. For example: "Codex cannot see `release-notes` because it exists only in `.claude/skills/`. If `/skills` in Codex lists it, I am wrong."

Run that check. If you were wrong, cross the cause off and take the next one. Reading and listing is free; do not edit config to find out.

## 5. Fix one thing

- Change the one layer that failed, in the way its docs describe. Install the one skill or add the one server. Do not copy a whole config folder across.
- If `oac doctor` showed missing or outdated files, `oac sync` is the fix: it writes them again from the project's manifest.
- Back up any file you edit, and show the change before touching config outside the project.
- Never move tokens or login files between agents or machines. Sign in again on the new one.
- Open a new session, check that the item is now listed, then repeat the request that failed. Both must pass.
- If it did not help, undo it before trying the next cause. Two half-fixes hide the real one.

## 6. Report

Keep it to five lines: what was missing, which layer dropped it, the check that showed it, what you changed, and the result of repeating the request.

If you could not reach the other machine or see what loaded, say so. Name the one command the user can run there to settle it, and call the cause a guess until they do.
