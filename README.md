# hankcraft-skills

Portable Agent Skills with native Codex and Claude Code plugin packaging.

## Install

Install the shared skills into Codex, Claude Code, Antigravity, or another supported client:

```bash
npx skills add hankcraft/hankcraft-skills
```

Install the native Codex plugin:

```bash
codex plugin marketplace add hankcraft/hankcraft-skills
codex plugin add hankcraft-skills@hankcraft-skills
```

Install the native Claude Code plugin from inside Claude Code:

```text
/plugin marketplace add hankcraft/hankcraft-skills
/plugin install hankcraft-skills@hankcraft-skills
```

## Update

```bash
npx skills update --global --yes
codex plugin marketplace upgrade hankcraft-skills
```

For Claude Code, run `/plugin marketplace update hankcraft-skills`.

## Structure

```text
.agents/plugins/marketplace.json          Codex marketplace
.claude-plugin/marketplace.json           Claude Code marketplace
plugins/hankcraft-skills/
├── .codex-plugin/plugin.json             Codex package metadata
├── .claude-plugin/plugin.json            Claude Code package metadata
└── skills/                               Canonical portable skills
docs/
└── maintain-agent-skills.md              Maintenance documentation
```

Published skills use `SKILL.md` under `plugins/hankcraft-skills/skills/`. See [Maintaining Agent Skills](docs/maintain-agent-skills.md) for the repository workflow.

## Included skills

- `system-design` — Design systems or reconstruct implemented architecture through a complete C4 markdown-to-LikeC4 workflow, with optional Hono/Bun implementation handoff.
  - `c4-modeling` — Elicit system context, containers, components, and relationships.
  - `code-to-c4` — Recover evidence-backed C4 models from existing code.
  - `likec4` — Generate and validate LikeC4 architecture source and views.
- [`web-app-design`](plugins/hankcraft-skills/skills/web-app-design/SKILL.md) helps you design a web app, translate brand positioning into UX decisions, decide where AI assistance fits, improve a workflow, or plan a UI design system. Use it for a design brief, a review, a prototype, or implementation. It also supports writing, localization, and review in Traditional Chinese for Taiwan and in English. Request either language or both for a product page or a single UI string.
- `hono-backend` — Build and maintain production Hono backends.
- `bun-toolchain` — Configure Bun TypeScript projects with Oxlint, Oxfmt, and Lefthook.
- `gcp-terraform` — Manage GCP infrastructure with Terraform in Bun monorepos.
- [`git-squash`](plugins/hankcraft-skills/skills/git-squash/SKILL.md) groups net changes into `spec`, `implementation`, then `testing`, with one commit per nonempty group by default. Required test updates and regression cases stay with the implementation. Independent acceptance tests go last. Check off each OpenSpec task in the first commit that completes and verifies it.
- [`create-pr`](plugins/hankcraft-skills/skills/create-pr/SKILL.md) — Draft or open a GitHub pull request or GitLab merge request using the repository template and Traditional Chinese bullets.

## Validate

```bash
uvx --from skills-ref==0.1.0 agentskills validate \
  plugins/hankcraft-skills/skills/system-design
uvx --from skills-ref==0.1.0 agentskills validate \
  plugins/hankcraft-skills/skills/system-design/c4-modeling
uvx --from skills-ref==0.1.0 agentskills validate \
  plugins/hankcraft-skills/skills/system-design/code-to-c4
uvx --from skills-ref==0.1.0 agentskills validate \
  plugins/hankcraft-skills/skills/system-design/likec4
uvx --from skills-ref==0.1.0 agentskills validate \
  plugins/hankcraft-skills/skills/web-app-design
uvx --from skills-ref==0.1.0 agentskills validate \
  plugins/hankcraft-skills/skills/hono-backend
uvx --from skills-ref==0.1.0 agentskills validate \
  plugins/hankcraft-skills/skills/bun-toolchain
uvx --from skills-ref==0.1.0 agentskills validate \
  plugins/hankcraft-skills/skills/gcp-terraform
uvx --from skills-ref==0.1.0 agentskills validate \
  plugins/hankcraft-skills/skills/git-squash
uvx --from skills-ref==0.1.0 agentskills validate \
  plugins/hankcraft-skills/skills/create-pr
claude plugin validate .
```

Release by updating both plugin manifest versions together, committing the change, and tagging the repository with the same semantic version.
