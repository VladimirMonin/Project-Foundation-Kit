# Changelog

## 0.6.7 · 2026-12-20

- Add the universal (project-agnostic) **7-axis common-sense tester algorithm for the planning stage** (before writing code) to [pf-plan](pack/skills/pf-plan/SKILL.md), [planning.md.tmpl](pack/templates/instructions/planning.md.tmpl), [testing.md.tmpl](pack/templates/instructions/testing.md.tmpl), and [testing-strategy.md.tmpl](pack/templates/foundation/testing-strategy.md.tmpl): real environment vs dev mocks/AOT-obfuscated artifacts, day-2 life at real disk volume, feature/shared-resource collisions, visual/localization edges, UI responsiveness & copy honesty, Positive Execution Proof in structured logs, and live-UI parity in guides/smoke. A planning matrix generated before code must cover all seven axes (non-applicable ones marked `N/A` with reason).
- Add universal **obfuscation / ahead-of-time Python compilation limits** rules to [pf-quality](pack/skills/pf-quality/SKILL.md) and [testing.md.tmpl](pack/templates/instructions/testing.md.tmpl): f-string `<= 55` JoinedStr parts, `+` chains `<= 100` links, no nested kwonly-default `def`/`lambda`, no `return`/`continue` inside deeply nested `with` in loops/try/with — plus mandatory AST guard tests for every caught codegen bug and a live smoke of the built obfuscated artifact without env overrides.
- Bump [VERSION](VERSION), both READMEs, [UPSTREAM](pack/UPSTREAM.md) header, `pf-plan`/`pf-quality` metadata, and [ACCEPTANCE](docs/ACCEPTANCE.md).

## 0.6.6 · 2026-12-19

- Strengthen [quality](pack/references/quality.md), [pf-quality](pack/skills/pf-quality/SKILL.md), and [testing.md.tmpl](pack/templates/instructions/testing.md.tmpl) with three universal (project-agnostic) blind-spot prevention rules before major feature/release acceptance:
  - **Adversarial User-Journey Audit:** independent read-only auditor (not the author) verifies real production code without taking tests or docs on faith across 5 axes — concurrent actions & interruptions, day-2 stateful scenarios, real end-to-end wiring/init order in the assembled root UI/entrypoint, live step/batch progress on real volume, and copy/status honesty against actual code behavior.
  - **Day-2 Mutation Check:** stateful/indexed subsystems cannot pass on a single clean empty run — require building state, applying a live mutation (add/edit/delete record or toggle setting), and verifying honest operation or clear degradation without silent failure or discarding prior work.
  - **Positive Execution Proof:** `0 ERROR`/`Traceback` is insufficient — structured logs/events must explicitly prove that the declared primary path executed, treating any undeclared silent fallback as `FAIL`.
- Bump [VERSION](VERSION), both READMEs, [UPSTREAM](pack/UPSTREAM.md) header, `pf-quality` metadata, and [ACCEPTANCE](docs/ACCEPTANCE.md).

## 0.6.5 · 2026-12-19

- Expand [ux-visual-copy-audit](pack/skills/pf-ui-design/references/ux-visual-copy-audit.md) and [desktop-pyside6](pack/skills/pf-ui-design/references/desktop-pyside6.md) with live human-eye visual QA lessons:
  - Spacing & layout discipline: explicit `6–8 px` vertical air around dynamic level/progress bars, compact centered action groups in empty/drop zones, aligned form label columns without starving long fields, zero awkward gaps before inline status pills, and start-of-string cursor positioning for long editable fields.
  - Phase & theme hygiene: collapse or keep transparent inactive indicator slots on phase change (no leftover blank rectangles), enforce tonal separation for nested light-theme cards and subtle accent on the primary active card, keep temporary busy/blocked states calm (never alarm red), align header icon + title + compact version pill on one optical axis, and test live `light ↔ dark` theme switching without frozen local `setStyleSheet(...)` overrides.
  - Stray off-layout widget guard for native desktop apps (assert zero visible off-layout children in headers/roots after async background bridge updates).
  - Human-eye user checks (first-glance discoverability of primary controls, pluralization hygiene, no raw slugs or duplicate suffixes) and three mandatory veto criteria (`visual_hygiene_no_artifacts`, `contrast_and_affordance`, `task_discoverability_and_copy`) for the visual QA funnel.
- Bump [VERSION](VERSION), both READMEs, [UPSTREAM](pack/UPSTREAM.md) header, `pf-ui-design` metadata, and [ACCEPTANCE](docs/ACCEPTANCE.md).

## 0.6.4 · 2026-12-18

- Add optional, model-agnostic 2-stage decision-model self-check funnel guidance across [pf-ui-design](pack/skills/pf-ui-design/references/ux-visual-copy-audit.md) and [pf-quality](pack/skills/pf-quality/SKILL.md): dry-run cost sizing & disposable staging, cheap per-item screening, targeted deep review with spec context, rubric false-positive hygiene, and mandatory direct verification of top signals without replacing deterministic tests or direct review.
- Bump [VERSION](VERSION), both READMEs, [UPSTREAM](pack/UPSTREAM.md) header, `pf-quality`/`pf-ui-design` skill metadata, and [ACCEPTANCE](docs/ACCEPTANCE.md).

## 0.6.3 · 2026-12-18

- Update [pf-ui-design](pack/skills/pf-ui-design/SKILL.md) and [ux-visual-copy-audit](pack/skills/pf-ui-design/references/ux-visual-copy-audit.md) with layout, affordance, feedback-deduplication, and multi-screen QA funnel guidance:
  - Equal-height sibling card rows, explicit dropdown/picker chevrons, and mandatory open-menu / context-menu states.
  - Contrasting rounded-square icon badges (`1 px` border, ≥3:1 contrast) for OS tray/panel icons on unknown light/dark backgrounds.
  - Single-primary-channel feedback rule (no competing toast + modal for the same event).
  - Two-stage visual QA funnel guidance (low-res screening across full render sets → high-res targeted inspection against `UI Spec`).
- Bump [VERSION](VERSION), both READMEs, [UPSTREAM](pack/UPSTREAM.md) header, and [ACCEPTANCE](docs/ACCEPTANCE.md).

## 0.6.2 · 2026-12-18

- Update [pf-ui-design](pack/skills/pf-ui-design/SKILL.md) and its tool-agnostic UX references ([ux-spec-and-core](pack/skills/pf-ui-design/references/ux-spec-and-core.md) and [ux-visual-copy-audit](pack/skills/pf-ui-design/references/ux-visual-copy-audit.md)):
  - Add two tooltip classes: Class A (short buttons/toggles ≤140–160 chars) and Class B for complex settings (three clean paragraphs separated by `\n\n` with no manual intra-paragraph `\n`: user effect without jargon needles → choice guide → safe default anchor).
  - Add clarity principles ("forest before trees" 1-line group subtitle, "meaning lock", keeping non-technical users comfortable) and corresponding checks under User Lens.
  - Replace the two-language-only rule with multi-locale support (`2–5+` languages without 2×N redraws): one canonical layout on the longest language (`RU`, +25–30% width reserve), character budgets in `UI Spec`, and a single overflow stress check.
- Bump [VERSION](VERSION), both READMEs, [UPSTREAM](pack/UPSTREAM.md) header, and [ACCEPTANCE](docs/ACCEPTANCE.md).

## 0.6.1 · 2026-12-13

- Add [plan-presentation](pack/skills/pf-plan/references/plan-presentation.md) to `pf-plan`: a cognitive-ergonomics protocol for presenting and agreeing a technical plan in chat — silent project-rule defaults, a reversibility filter for expensive-to-rework decisions only, plain-language numbered statements with visual air, a short horizontal Mermaid flow diagram only when a flow exists, console-first answering (`делай` · `раскрой N` · `N: свой вариант`) with honest `Nb` semantics, and `<details>` spoilers only where they render.
- Link the protocol from [pf-plan](pack/skills/pf-plan/SKILL.md) step 8 (handoff) and add one working-cycle anchor to [AGENTS.md.tmpl](pack/templates/AGENTS.md.tmpl) for the same concise plan-agreement habit.
- Attribute the plan-presentation idea to Lucas Meijer's `lplan` in [UPSTREAM](pack/UPSTREAM.md) as an independent Russian adaptation for PFK and console-first workflows; no verbatim text or third-party package is copied.
- Preserve the eleven-skill `pf-*` contract, checker behavior and the 48-test suite unchanged; bump [VERSION](VERSION), both READMEs and the [ACCEPTANCE](docs/ACCEPTANCE.md) record.

## 0.6.0 · 2026-12-13

- Add the eleventh named `pf-*` skill, conditional read-only [pf-deep-research](pack/skills/pf-deep-research/SKILL.md): a nine-stage evidence loop (clarify → object map → impact map → tracing → root causes → impact assessment → independent check → synthesis → stop) for complex or risky code areas before editing or planning. It never edits code and does not replace `pf-plan` for small obvious fixes; it links directly to the single owners [lifecycle](pack/references/lifecycle.md), [quality](pack/references/quality.md), [change-impact](pack/references/methods/change-impact.md) and the [research form](pack/templates/documents/research.md.tmpl), with three references on subject/impact maps, evidence/confidence and interview routing/report.
- Route `pf-plan` step 5 to `pf-deep-research` for complex or risky areas and add an optional `{{deep_research_route_or_remove_if_not_needed}}` line next to the UI route in [AGENTS.md.tmpl](pack/templates/AGENTS.md.tmpl).
- Keep [pf-ui-design](pack/skills/pf-ui-design/SKILL.md) as the single UI skill and fold in two tool-agnostic references: [ux-spec-and-core](pack/skills/pf-ui-design/references/ux-spec-and-core.md) (surface classification `app`/`site` × `web-flex`/`native-strict` × RU/EN/RU+EN × dark/light/both, tool-agnostic `UI Spec` contract with layout tree, semantic tokens, exact copy and five states, four-point pre-check, hard bans, UX heuristics and platform profiles) and [ux-visual-copy-audit](pack/skills/pf-ui-design/references/ux-visual-copy-audit.md) (grid/Cyrillic width reserve, RU+EN rules, light/dark themes, icon/tooltip/copy roles, three-lens UX audit, severity 0–4 and `[Layer/Frame] -> [Problem] -> [Fix]` blockers at levels 3–4). Donor attribution is paraphrased, non-verbatim, to `wondelai/skills`, `pbakaus/impeccable`, `jakubkrehel/skills` and `carlsz/ux-agent-skills` (MIT / Apache-2.0), recorded in [UPSTREAM](pack/UPSTREAM.md) and [THIRD_PARTY_NOTICES](pack/THIRD_PARTY_NOTICES.md).
- Enforce the exact eleven named `pf-*` skills in the checker and update tests: 48/48 unit tests, `--pack` checker 93 resources exit 0, plus a contamination sentinel test over `pf-deep-research` and `ux-*` references (no private machine/session markers).
- Document three installation and agent-discovery routes (project with explicit reading, project with client auto-discovery, machine-global) in both READMEs, with an explicit warning against copying individual `pack/skills/pf-*` folders into shared skill directories.

### 0.5.1 clarifications (commit 383baf2, released as part of 0.6.0)

- Reconcile a late failure with the repaired candidate and applicable proof of the same requirement; a different candidate alone neither reopens a defect nor proves it closed. Preserve the original failure.
- Scope deliberately cleared UI selection to the user's actual context. Let the accepted product contract decide whether query/tab/folder/resource navigation retains that scope or starts another.
- Route both testing forms to a real existing project section regardless of filename/heading, or to the installed package's quality rules by their actual path. Do not require a new quality document.
- Activate design-boundaries for meaningful responsibility/contract/guarantee/consumer-duty changes, not the mere addition of a local DTO or helper; retain the seven-step method.
- Qualify the call-count warning by the result/effect it cannot establish. Refine only existing AD-23, AD-31 and AD-32; no new skills, dependencies, mandatory documents or executed model/GUI claims.

## 0.5.0 · 2026-10-29

- Define simplicity as minimum sufficient whole-solution complexity. Add two conditional methods for justified design boundaries and explicitly requested complexity reduction; preserve useful adapters, real guarantees and the receiving project's architecture.
- Strengthen the existing quality owner with independent expectations, genuine special inputs, reached boundaries, honest substitution limits and bounded negative controls. Keep one production path; permit evidence-backed correction or removal of mistaken/obsolete tests without inventing RED for behavior-preserving changes.
- Route planning, command-first and quality skills to those methods; keep exactly ten skills, existing permissions, checker behavior and dependencies. Update only the relevant philosophy, architecture and testing forms, not already adapted consumer documents.
- Distinguish initial, deliberately cleared and disappeared UI selection. Link directly to the existing whole-screen coherence and single-source component checks; preserve result depth, platform choices and all thirteen byte-exact original articles.
- Reconcile late verification by run, candidate and requirement, preserving the original failure. Append finite AD-23–AD-33 definitions without claiming model/GUI execution or measured superiority. Source attribution, license notices and actual verification limits remain explicit in [UPSTREAM](pack/UPSTREAM.md) and [ACCEPTANCE](docs/ACCEPTANCE.md).

## 0.4.0 · 2026-10-26

- Complete the byte-exact Command-first 00–07 and FigCraft I–III/workbook/README library: seven additions, two explicitly updated editions, four unchanged originals. Preserve prior editions in Git history and update the single provenance map.
- Select visual reference, chosen prototype transitions or real interface before platform acceptance. Add a Django route without imposing React; keep common GUI execution/lifecycle guidance conditional and preserve Qt/React specifics.
- Strengthen compatibility, parameter presence, artifact ownership, partial/unknown effects, intermediate observations and actual-delivery checks in existing methods and forms; do not create a new backend or evaluation engine.
- Add three requested skills: pf-retrospective, read-only pf-memory-inventory with a version-bound Pi route, and pf-caveman for clear explanations. Keep provider operations, global profiles and application execution outside this release.
- Update the exact ten-skill checker contract, thirteen source snapshots, relocation/link controls and finite application definitions. Report precisely allowlisted missing historical research as `link.source_not_shipped: not_checked`, never as a verified link.
- Retain ECC/UIZZE MIT notices and the Caveman Apache-2.0 license plus applicable notices. Structural/source/package checks do not establish GUI, model behavior, live-memory inventory or automatic client discovery; see [ACCEPTANCE](docs/ACCEPTANCE.md).

## 0.2.1 · 2026-10-22

- Link both companion projects without duplicating their versions or implying automatic installation.
- Clarify that installing an accepted release differs from developing one; reuse applicable evidence and reserve live experiments for material external-contract uncertainty.
- Distinguish implemented diagnostic limits, cache freshness and actual retention; document missing rotation as a concrete remainder instead of adding a logger.

## 0.2.0

- Repair bounded Markdown parsing on the real Checker path: code-formatted link/reference labels retain targets and textual identity; ATX anchors retain code words; literals remain excluded with complete equal-length backtick delimiters.
- Make acceptance follow receiving-project policy without weakening required independent review; add a complete minimal adoption example and clarify optional forms/profile YAML.
- Add conditional contract-evolution, change-impact and behavior-regression methods; document roles and significant intentional removals without a new ledger.
- Deliver standalone pf-ui-design with web/React and desktop/PySide6 references, optional plan form, strict six-skill checks and full-pack relocation tests.
- Preserve pinned ECC/UIZZE provenance and both MIT notices; no donor runtime, hooks, services or new dependencies.
- Independently accept the implementation, two clean fixture applications and bounded corrected-Stage1/final AD-01–12 runs; retain native/visual and external-production limits without claiming benchmark superiority. See [ACCEPTANCE](docs/ACCEPTANCE.md); no release/tag is implied by this source revision.

## 0.1.0

- Five cooperating skills for bootstrap, planning, knowledge maintenance, quality and guides.
- Adaptable foundations, working instructions, document and guide templates, and optional Obsidian views.
- Explicit-read and project-scoped integration guidance; no automatic merger or required global setup.
- Read-only structural checker with a pinned PyYAML dependency, unit tests and two synthetic application inputs.
- Public distribution under the MIT license. Private development reports and original commit metadata are not included in the public snapshot.

See [verification boundaries](docs/ACCEPTANCE.md). Structural checks do not establish agent behavior or compatibility with every client.
