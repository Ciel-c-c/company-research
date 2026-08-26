# Company Research

An installable Codex/Agent Skill for commercial company research: business model, products and customers, competition, financial quality, moat, management, capital structure, strategy, events, downside, and 2–3 year scenarios.

## Install

Unzip or copy the `company-research` folder into your compatible skills directory, commonly `$CODEX_HOME/skills/` or `~/.codex/skills/`. Restart or refresh the agent if discovery is not automatic.

## Invoke

- `Use $company-research to analyze Company X in Standard mode.`
- `用 $company-research 快速研究公司 X，重点看商业模式、现金流和竞争格局。`
- `Use $company-research in Deep mode to pressure-test Company X's moat and 2–3 year strategy.`

If mode is omitted, `Standard` is used. A company name is sufficient; entity, geography, and decision-context assumptions are stated when needed.

## Package map

- `SKILL.md` — routing, workflow, evidence contract, and output gate
- `references/source-ranking.md` — source quality and independence
- `references/analysis-framework.md` — detailed analytical playbook
- `references/red-flags.md` — warning signals and corroboration tests
- `templates/company-research-report.md` — required report contract
- `evals/quick-cases.md` — behavioral evaluation cases
- `agents/openai.yaml` — Codex UI metadata

## Boundaries

Use `industry-research` for a full sector map and `career-due-diligence` for a role, manager, offer, or personal fit decision. This skill can import their findings while preserving source provenance and confidence.

The output is research support, not personalized investment, legal, accounting, or financial advice. Private-company and segment data may be unavailable; the skill exposes those gaps instead of filling them.
