# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [Unreleased]

### Added

- **Research freshness check** (`commands/core/research_codebase.md`): research documents record `cited_paths` in their front matter, and a new "Refreshing an existing research document" section checks a document against `git diff --stat <git_commit>..HEAD -- <cited_paths>` before it is reused, re-researching only the sections whose cited paths changed. `thoughts-analyzer` now reports each document's `git_commit` and flags its code claims as a snapshot, not current fact.
- **plan-skeptic: state that outlives one run** (`agents/plan-skeptic.md`): a sixth hunt item for plans that store state a later run reads back. The plan must say how IDs stay stable across runs, how a missing or malformed earlier entry is handled, and how an unfinished entry is picked up again.

## [2.0.0] - 2026-08-24

### Added

- **Self-updating installer** (`setup.sh` + `scripts/installer_support.py`): every install now writes `.project-specs.json` into the target project, recording the source, the reference, the exact revision, the provider, the mode, and a SHA-256 fingerprint per installed file. `--from=<git-url>` installs with no local clone, mirror-cloning into a cache (`SPECS_CACHE`, default `$XDG_CACHE_HOME/project-specs`) and exporting one revision. `--ref=<branch|tag|revision>` selects what to install; a branch is tracked, a tag or revision pins the install. `--update` reads the record, fetches, and reinstalls with no arguments — a developer no longer needs to know where the framework clone lives or remember to pull it. `--check` reports how far behind the install is, the newest revision available, and the change-log entries added since, exiting 1 when a newer revision exists so CI can gate on it; a pinned install is told its tracked branch moved without being moved. The copy engine is now per-file: a file whose content no longer matches its recorded fingerprint is kept and listed under "Kept your local changes", which ends the unconditional overwrite of `pr_description.md` and the `rm -rf` of `conventions/` and `standards/`. Link mode covers the convention documents and the standards registry, not just agents and commands, and falls back to copying against a fetched source (whose export is temporary). New `/specs_update` command reports and applies updates from inside an agent session. New `scripts/test_installer.py` carries 25 named, individually runnable groups against `file://` fixtures (no network), wired into CI as an `installer-behavior` job. Design rationale and the options rejected (submodule, subtree, shared symlink, package) in `thoughts/decisions/framework-distribution-and-updates.md`.
- **Codex-style standards enforcement** (adapted from Cloudflare's engineering-standards Codex): conventions now double as machine-enforceable standards. Opted-in conventions carry front matter (`domain`, `status: enforced|approved`, `sdlc_stage`) and write requirements with bold RFC 2119 keywords; `standards/extractor.py` extracts every SHOULD/MUST sentence into `standards/statements.json` (committed registry, stable text-derived slugs, deterministic output). New `/check_standards` command (`commands/core/check_standards.md`) filters the registry to the current SDLC stage and reports findings by severity — wired into `/validate_plan` (a MUST violation on an enforced standard fails validation), `/describe_pr` (pre-flight warning before PR creation), `/create_plan` and `/spec` (recommendations only). First batch enforced: `naming-conventions`, `pr-decomposition` (including a new hard rule: diffs over 1,000 lines MUST be stacked), `workflow-patterns`. Second batch approved (non-blocking): `program-design`, `three-layer-architecture`, `criterion-binding`. Lifecycle (approved→enforced promotion, waivers, ownership) in `conventions/standards-governance.md`; enforcement matrix tunable via the `standards:` block in `specs.config.yaml`. CI gains a `standards-drift` job (`extractor.py --check`) and `validate.py` gains `check_standards_registry`.
- **Distributable read-only agent skills** (`skills/.curated/` + `scripts/build_skills.py`): the read-only agents are now published in the vercel-labs/skills community shape (`SKILL.md` with `name` + `description`), installable into 70+ agent tools via `npx skills add dj-haile/project-specs`. `build_skills.py` generates them from the agent sources (preserving `model`/`tools` under `metadata:` for provenance and rewriting relative links to absolute GitHub URLs); a `skills-drift` CI job regenerates and `git diff --exit-code`s them so they can't rot. The framework-coupled commands are intentionally NOT exported (they expect `specs.config.yaml`/`conventions/`); rationale and full design in `thoughts/shared/decisions/2026-08-01-skills-cli-distribution.md`. The `skills/_template` is marked `metadata.internal: true` so the CLI never offers it. `validate.py` now checks every `SKILL.md` carries `name` + `description` (or is marked internal). `--provider=claude` install remains byte-identical (setup.sh never copies source `skills/`).
- **plan-skeptic agent** (`agents/plan-skeptic.md`): an adversarial, fresh-context reviewer that reviews an implementation plan *before* any code is written, biased to disprove it. Hunts for unverified assumptions, uncheckable phase success criteria, files the plan edits but never read, scope creep/gaps vs the spec, and irreversible steps without rollback. Returns numbered objections by severity (blocking/concern/note) with `file:line` evidence, or an explicit "no blocking objections" verdict. Adapted from agent-skills' doubt-driven-development. Wired into `validate_plan.md` as a capability-gated Step 1.5 (spawn the agent when `capabilities.subagents: true`, else perform the same review inline per the agent file), with a "Plan Review Findings" block added to the validation report.
- **Routing evals** (`scripts/run_evals.py` + `evals/cases/*.json`): a deterministic, CI-safe check that user phrasings route to the correct command/agent and that no two descriptions collide. Builds a stemmed TF‑IDF index over all command/agent `name` + `description` frontmatter (Python + PyYAML only — no Node, no network, no randomness), then asserts positive prompts rank their command within `top_k`, negative prompts don't steal another command's prompt, and no two descriptions exceed a cosine-similarity collision threshold. Covers the priority near-neighbor pairs (`create_plan`/`ticket_plan`, `research_codebase`/`ticket_research`, `ticket_oneshot`/`founder_mode`, `codebase-locator`/`codebase-pattern-finder`, `thoughts-locator`/`thoughts-analyzer`). A failure means "fix the description," not "fix the eval" — see `evals/README.md`. Wired into CI as a new `routing-evals` job in `.github/workflows/validate.yml`.
- **Program design step** in `create_plan.md`: New Step 4 between plan structure and detailed writing. For medium and large tasks, requires three artifacts before implementation begins: call-stack tree diff (control flow changes with +/- markers), file-tree diff (new/modified/deleted files), and key types + method signatures. These surface structural decisions where they cost minutes to change, not inside the PR where they cost hours.
- **End-to-end phase execution** in `create_plan.md`: Replaced the layer-at-a-time "Common Patterns" (all DB first, then all services, then all API, then all frontend) with end-to-end guidance. Each implementation phase cuts through the full stack and produces a reviewable 100–200 line increment. The first phase is always a tracer bullet proving end-to-end integration.
- Anti-rationalization entries for skipping program design and for defaulting to one layer at a time.
- Program Design section added to the plan template (call-stack changes, file-tree changes, key types & signatures).

- **Multi-provider support** (Claude Code, OpenAI Codex CLI, Cursor) from a single neutral source. Claude Code remains the reference implementation.
- **Provider manifests** (`providers/<name>/manifest.yaml`): declarative per-provider install location, format transform, model-tier defaults, and capability flags (subagents, MCP, tool-frontmatter, model-pinnability).
- **`setup.sh --provider=<name>`**: manifest-driven installer. Reads manifests via an embedded `python3`/PyYAML helper (no `yq` dependency). For Codex it transforms commands into Skills (`.agents/skills/<name>/SKILL.md`) and agents into TOML (`.codex/agents/`), and writes `AGENTS.md`. Installs the `conventions/` the commands reference so links resolve in target projects.
- **Capability-gated subagent fallback** (`conventions/subagent-fallback.md`): core commands spawn research agents in parallel when `capabilities.subagents: true`, else perform the same research inline/sequentially. Referenced from `create_plan`, `spec`, `research_codebase`, `validate_plan`.
- **Ticket integration modes** (`conventions/ticket-integration.md`): `ticket_integration: mcp|cli|none` with `ticket_cli` for the CLI mode; integration commands resolve ticket ops accordingly.
- **Provider portability convention** (`conventions/provider-portability.md`): manifest schema, capability gating, model-tier resolution, format transforms, and how to add a provider.
- **Provider-Dependent Patterns** table in `conventions/model-assumptions.md` for re-evaluating provider assumptions on add/upgrade.
- **Example configs** for `codex` and `cursor` under `examples/`.
- Prerequisites section in README (bash + python3/PyYAML, install-time only).

### Changed

- **BREAKING — `--update` now fetches.** It reads the source and reference from the target's `.project-specs.json` and re-fetches them, instead of copying whatever sits beside the installer script. An update no longer reflects uncommitted local edits in a clone; it reflects the recorded source's committed state. Pass `--from` to override the recorded source.
- **BREAKING — evidence record fields renamed**: `edge` → `outcome`, `result` → `output` (`conventions/criterion-binding.md` §4). Nothing parses these records, so no tooling breaks, but records written under the old names read as malformed. Existing evidence files in this repo were updated in place; no recorded run, command, or code state was altered.
- **`slice` → `phase` throughout `create_plan.md`.** The plan template mixed "Slice 1" with "Phase 2" for the same unit, while the binding table in `criterion-binding.md` already called the column Phase. "Vertical" and "horizontal" are replaced by what they describe: end to end, versus one layer at a time. In-flight plans using the old heading still read fine; nothing enforces the word.
- **Model frontmatter → semantic tiers**: commands/agents declare `model: planning|analysis|quick` instead of literal `opus|sonnet|haiku`. The `models:` block in `specs.config.yaml` (and per-provider manifest defaults) maps tiers to concrete models, so model choice is retuned in one place.
- `specs.config.yaml` gains `provider`, `ticket_integration`, and `ticket_cli` keys.
- README retitled "Provider-Agnostic Spec Framework"; added Supported Providers section.
- **Backward compatible:** `--provider=claude` (the default) installs byte-identically to prior behavior; existing Claude Code projects are unaffected unless they opt into another provider or re-run setup.

- **Anti-rationalization tables** ("Common Shortcuts to Avoid") in core commands: `create_plan`, `implement_plan`, `validate_plan`, and the new `spec` command. Pre-written rebuttals to common excuses agents use to skip workflow steps. Based on patterns from [Addy Osmani's Agent Skills research](https://addyosmani.com/blog/agent-skills/).
- **Spec command** (`commands/core/spec.md`): New `/spec` command that produces a requirements specification with acceptance criteria before `/create_plan`. Separates "what are we building" from "how are we building it."
- **Scope discipline** in `implement_plan.md`: Hard rule requiring the agent to STOP and present deviations before modifying any file not listed in the plan.
- **Workflow router** in `AGENTS.md`: Decision tree and quick-reference table helping users and agents pick the right command sequence for any task type.
- **Progressive disclosure** guidance in `conventions/three-layer-architecture.md`: File structure and context-loading best practices to prevent attention degradation.
- **Spec-first workflow** pattern in `conventions/workflow-patterns.md`: New workflow pattern showing `/spec` → `/create_plan` → `/implement_plan` flow.
- **Usage guide** (`examples/usage-guide.md`): Comprehensive guide with concrete examples for all new features.
- Spec-awareness in `create_plan.md`: Plan command now checks for and references existing spec documents.

- **Verification hardening** in `implement_plan.md`: Removed the "skip pause for consecutive phases" escape hatch. Verification between phases is now non-negotiable — the agent must present results and wait for human confirmation after every phase.

## [1.0.0] - 2026-03-24

### Added
- Initial release of reusable Claude Code spec framework
- 6 reusable agents (codebase-analyzer, codebase-locator, codebase-pattern-finder, thoughts-analyzer, thoughts-locator, web-search-researcher)
- 11 core commands (create_plan, iterate_plan, research_codebase, implement_plan, validate_plan, commit, describe_pr, debug, create_handoff, resume_handoff, local_review)
- 7 integration commands (ticket_plan, ticket_research, ticket_impl, ticket_oneshot, ticket_manage, founder_mode, create_worktree)
- specs.config.yaml configuration system
- setup.sh installer with --link, --copy, and --update modes
- Skill template with annotated SKILL.md
- 5 conventions documents
- 3 example configurations (api-service, frontend-app, data-pipeline)
- PR description template

### Changed
- Consolidated 3-variant commands (create_plan, iterate_plan, research_codebase) into single config-driven files
- Parameterized Linear-specific commands into generic ticket_* commands
- Removed all external process manager dependencies
- Inlined worktree creation logic (no external script dependency)
