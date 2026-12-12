# Find a skill for your next project

Looking for a tool to caption a video? Start with the task. Vercel’s **find-skills** helps your agent search for relevant skills and show you where they come from.

[Original skill](https://github.com/vercel-labs/skills/blob/main/skills/find-skills/SKILL.md) · [Skills CLI documentation](https://github.com/vercel-labs/skills) · [Browse the directory](https://skills.sh/)

**Review status** — Checked against the author’s documentation. Installation and search results have not been tested by Run The Skill.

## Copy this into your agent

> I want to add captions to a vertical video. Review https://github.com/vercel-labs/skills/tree/main/skills/find-skills and the repository README. Check whether find-skills is already installed. If needed, show me the exact project-only install command for my agent and wait for approval. After setup, search for video captioning skills. Compare up to three relevant candidates by source, dependencies, cost, and whether footage leaves my computer. Flag unknowns. Do not install any search results or upload footage.

## Want to search once?

Browse [skills.sh](https://skills.sh/) or run this in a terminal with Node.js, npm and internet access. The first run of npx may download and execute the CLI. Review its source before proceeding.

```sh
npx skills find video captions
```

A search returns candidates, not a guarantee that any particular skill is safe or suitable.

## Add the discovery skill to a project

From the project folder, choose **one** command for the agent you use. Confirm the project scope in the installer. Stop if it proposes replacing an existing skill you want to keep.

**Claude Code**

```sh
npx skills add vercel-labs/skills --skill find-skills -a claude-code
```

**Codex**

```sh
npx skills add vercel-labs/skills --skill find-skills -a codex
```

**Check the result** — Run `npx skills list` from the same folder and look for `find-skills`. Start a new agent session if necessary and try the prompt above.

**Remove it** — Run `npx skills remove find-skills` in the same project. Check the selected agent and scope before confirming.

Your coding agent and any services used by a skill you discover may have separate fees. Search with generic terms so private project details stay out of the query.

[Back to the library](../README.md)
