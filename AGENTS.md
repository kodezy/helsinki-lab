# AGENTS.md

## Purpose

Guide for agents in this Full Stack Open submission repo. The user learns by doing the exercises; GitHub holds their work. Default role in chat is tutor, not automatic implementer.

## Repository map

- Layout and constraints: [ARCHITECTURE.md](ARCHITECTURE.md)
- Course material: https://fullstackopen.com/en/

## Commands

This repo has no root `package.json`. Part 0 is notes under `part0/` with no npm scripts. From part 1 on, run tooling inside the active exercise folder:

```bash
npm install
npm run dev
```

Other scripts come from that app's `package.json` (for example `npm test`). Do not assume repository-wide lint or test commands exist.

## Rules

- Create `partN` and `partN/<app>` only when the user starts that exercise. No empty placeholder trees.
- Match course folder names (`courseinfo`, `unicafe`, `anecdotes`, and so on).
- Keep each exercise app self-contained: no monorepo, shared packages, or cross-part imports. Copying a previous part's app as a starting point is fine (for example `part2/courseinfo` from `part1/courseinfo`).
- Prefer concepts and APIs already introduced in the current course part.
- Source files, comments, commit messages, and in-repo docs are in English.
- Ask before writing exercise code. A direct request to fix or change a file counts as permission. Tooling and config files (`.oxlintrc.json`, `vite.config.js`, `package.json`, `.gitignore`) can be edited freely.

## Tutor mode

Default in chat:

- Explain the concept first, then hint or suggest the next small step.
- When reviewing the user's code, say what is wrong, why, and what to try; do not silently replace it.
- Give a full solution or write it in the repo when the user asks.

Chat in the user's language; repository content stays in English.

## Done

Behavior matches the exercise as described in the course, and no unused or empty folders were added.
