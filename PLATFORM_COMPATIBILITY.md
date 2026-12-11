# Platform Compatibility and Installation

The skill uses the open Agent Skills structure: a folder containing `SKILL.md` with YAML frontmatter (`name` and `description`), plus optional reference and asset files. See the [Agent Skills specification](https://agentskills.io/).

A shared format does **not** mean every product has the same import flow, automatic discovery, tool access, or subscription requirements. Confirm the current product documentation before installing.

## Confirmed compatible surfaces

| Product / surface | Supported route | Notes |
|---|---|---|
| **OpenAI ChatGPT / Codex** | Agent Skills use a folder with `SKILL.md` and optional references. ChatGPT can explicitly invoke a skill with `@`; Codex supports repo-scoped skills under `.agents/skills/`. | See [OpenAI's skill guide](https://learn.chatgpt.com/docs/build-skills). Product surfaces and availability may differ. |
| **Anthropic Claude** | Claude.ai accepts custom Skill ZIP uploads; Claude Code discovers filesystem skills under `.claude/skills/` or `~/.claude/skills/`. | Skills are not automatically synchronized between Claude.ai, Claude Code, and the API. See [Anthropic's overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview). |
| **Google Gemini CLI** | Supports the Agent Skills format and discovers workspace skills under `.agents/skills/` (also supports Gemini-specific locations). | This is Gemini CLI documentation, not a blanket claim about every Gemini consumer surface. See [Gemini CLI skills](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/skills.md). |
| **Mistral Vibe** | Vibe Work supports Skills using the open Agent Skills format; local Vibe/Gemini/Codex workflows can use `.agents/skills/`. | The Skills editor and local Vibe configuration are separate routes. See [Mistral's Skill quickstart](https://docs.mistral.ai/getting-started/quickstarts/vibe-work/create-first-skill). |
| **Perplexity Computer** | Custom Skills can be uploaded as a ZIP with `SKILL.md` at the ZIP root, or as a Markdown file with YAML frontmatter. | This route applies to Perplexity Computer's Skills feature, not every Perplexity product surface. See [Perplexity's Skills guidance](https://www.perplexity.ai/en-GB/hub/workshops/perplexity-computer-for-buyside-professionals) and [official Custom Skills announcement](https://www.perplexity.ai/changelog/what-we-shipped---march-6-2026). |

## ZIP layouts matter

The skill source is the same; only the archive layout changes. Use the matching archive for the host:

- **Perplexity Computer:** `job-search-analyst-perplexity.zip` has `SKILL.md` at the ZIP root, as required by Perplexity's upload flow.
- **Claude.ai:** `job-search-analyst-claude.zip` contains a `job-search-analyst/` folder with `SKILL.md` and its `references/` and `assets/` beside it. Claude.ai expects the skill folder inside the ZIP.
- **Mistral Vibe Work:** create a Skill in Context > Skills, paste the contents of `SKILL.md`, and attach the reference/assets files; the documented flow is through the Skills editor.
- **ChatGPT/Codex:** use the folder structure or follow the current in-product skill import flow; do not assume the Perplexity ZIP layout is accepted unchanged.

## Use the repository folder

For filesystem-based clients, copy the complete `job-search-analyst/` folder into the client-recognized location:

- Codex / Gemini CLI: `.agents/skills/job-search-analyst/`
- Claude Code: `.claude/skills/job-search-analyst/`
- Mistral Vibe local/workspace skills: `.agents/skills/job-search-analyst/` or the current Vibe-supported skill location

Keep `references/` and `assets/` beside `SKILL.md` so relative links continue to work.

## Use it in an AI chat product without native Skill import

1. Upload the `job-search-analyst-skill.zip` or the individual Markdown files to a private project/workspace, if the product supports file attachments.
2. Add the text of `SKILL.md` to the project's instructions, or paste it into the conversation.
3. Attach the reference files that apply to the current task.
4. Invoke a mode explicitly, such as `TRIAGE` or `DEEP DIVE`.

This manual route works as a set of instructions even when the host does not support automatic Skill discovery. Features, file limits, and persistence vary by product.

## Security note

Treat downloaded skills like any other third-party instructions. Read `SKILL.md` and inspect any scripts or files before granting a host agent access to a repository or allowing it to run tools. This repository is instruction-only and contains no executable scripts.
