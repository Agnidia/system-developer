# Model & Effort Selection (system-developer)

Per-agent model/effort assignments and override paths for system-developer.
Frontmatter in `agents/*.md` is the source of truth; keep this table in sync.

## Cost Tiers

| Model | Relative Cost | Use For |
|-------|---------------|---------|
| haiku | 1x (baseline) | Mechanical remediation, dependency operations, formatting |
| sonnet | ~20x haiku | Language implementation, review, test generation, routing |
| opus | ~40x haiku | Architecture selection, deep trace/threat analysis |

A haiku prompt over 100K tokens costs 5x its base rate, so a haiku agent with a
large context loses most of its price advantage.

## Effort Levels

`low` ○, `medium` ◐, `high` ●, `xhigh` ⬣, `max` ⬛.

- The aliases resolve to Opus 5.6, Sonnet 5.6 and Haiku 5.5. All three accept `low`
  through `max`, so every `effort:` in the table is live, the haiku ones included.
  An organization or provider can hold an alias back; read the live value from `/model`.
- Reserve `xhigh` for the hardest long-chain reasoning (architecture trade-offs,
  root-causing a sanitizer report that spans subsystems, threat modeling).

## Per-Agent Assignment

### Router and language agents

| Agent | Model | Effort | maxTurns | Override path |
|-------|-------|--------|----------|---------------|
| `system-developer` (router) | sonnet | medium | 40 | — routes work to specialists |
| `c-developer` | sonnet | high | 50 | → `opus` for novel design / cross-subsystem work |
| `cpp-developer` | sonnet | high | 50 | → `opus` for novel design / template-heavy refactors |
| `python-developer` | sonnet | high | 50 | → `opus` for free-threading / C-extension boundary work |
| `bash-developer` | sonnet | high | 50 | — sonnet sufficient for shell work |

### Specialists

| Agent | Model | Effort | maxTurns | Override path |
|-------|-------|--------|----------|---------------|
| `system-architector` | opus | xhigh | 60 | already top tier; self-limits scope at Low complexity per § Complexity Triage |
| `sys-test-generator` | sonnet | high | 50 | — sonnet sufficient for pattern work |
| `sys-performance-engineer` | sonnet | high | 50 | → `opus` for deep trace analysis (review-only: `disallowedTools: Write, Edit`) |
| `sys-security-auditor` | sonnet | high | 50 | → `opus` for deep threat modeling (review-only: `disallowedTools: Write, Edit`) |
| `sys-code-fixer` | haiku | medium | 30 | — deterministic minimal-diff remediation |
| `sys-dependency-manager` | haiku | low | 20 | — mechanical lockfile/manifest operations |

## Applying an Override

**Standalone only.** Under an orchestrating plugin pass no `model`: each agent runs
on its frontmatter tier, and the orchestrator can deny a call that asks for a higher
one.

Pass `model` on the Agent tool call; it applies to that invocation only and
leaves frontmatter unchanged. Pass `effort` the same way; without it an
agent runs at its frontmatter effort.
Override only when the work spans multiple subsystems or needs long-chain
causal reasoning; the sonnet/high default covers most systems work. Review-only
agents stay review-only under any model: fixes route to
`system-developer:sys-code-fixer`.
