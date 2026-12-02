---
name: ohos-design-arkui-spec-generator
description: >-
  Generate or backfill feature specification documents for existing ArkUI ace_engine implementations.
  Use when the user asks to "generate spec", "backfill spec", "produce spec for existing feature",
  "document existing capability" (or Chinese equivalents like "生成规格", "补录规格", "特性规格", "规格文档", "已有特性文档化"),
  or names a feature path like "04-common-capability/03-common-attributes/01-layout-attributes/Feat-XX-XXX".
  Covers Feat decomposition, multi-round scope clarification, source-code verification, SDK API cross-check,
  spec generation, and incremental design-doc merging.
metadata:
  author: openharmony
  scope: domain
  stage: design
  domain: arkui
  capability: spec-generator
  version: 0.2.0
  status: trial
  tags:
    - arkui
    - spec
    - design
    - ace-engine
  related-skills:
    - ohos-req-arkui-spec-generator
---

# ArkUI Existing-Feature Spec Generator

Backfill specification documents for features **already implemented** in the ArkUI ace_engine codebase. The output feeds the SDD flow, which uses these specs to guide incremental design for future changes. Core principle: **the current implementation IS the spec** — questionable behaviors may only be annotated (as risks/notes), never modified.

## Feature taxonomy (FuncID / FeatID)

ArkUI specs live in a 3-level functional-domain tree. The **single source of truth** is `specs/registry/functions.yaml` (for FuncID / functional domains) and `specs/registry/features.yaml` (for FeatID / feature specs). `specs/index.md` is **generated output** — never hand-edit it.

L1 categories: 01-架构通用设计, 02-跨平台适配层, 03-引擎框架层, 04-通用能力层, 05-组件层, 06-通用接口层, 07-前端层, 08-NDK, 09-开发者工具, 10-产品化定制. Each L1 contains L2 sub-domains, each L2 contains L3 functional domains. Full tree lives in `specs/registry/functions.yaml`. Example:

```
04-通用能力层
   03-通用属性
      01-布局属性       ← FuncID = 04-03-01, path: 04-common-capability/03-common-attributes/01-layout-attributes/
      02-视效属性       ← FuncID = 04-03-02
```

- **FuncID** = 3-segment number (e.g. `04-03-01`), identifies a functional domain (the 3rd-level node)
- **FeatID** = `Feat-NN`, identifies one feature within that domain
- **FuncID + FeatID** uniquely identifies a feature system-wide
- Each functional domain owns **one** `design.md`; each feature owns one `Feat-NN-<name>-spec.md`
- Directory under `specs/` mirrors the tree (English-slug names — e.g. `04-common-capability/03-common-attributes/01-layout-attributes/`)
- FeatIDs under the same FuncID must be **contiguous** from `Feat-01`; do not skip numbers

If the target feature is **not yet registered** in the registry, add entries to the YAML files and create the directory path under `specs/` before doing anything else. Confirm the FuncID with the user when the mapping is ambiguous.

## Workflow (execute in order)

### Questioning discipline (applies in every step — all runtimes)

This skill runs in multiple runtimes, each with a different way to ask the user: **Claude Code** → the `AskUserQuestion` tool; **OpenCode** → the `question` tool; **Codex** → no structured question tool. The questioning steps below **MUST NOT be skipped in any runtime** — when a runtime has no such tool (Codex), ask via **plain text** instead. A skipped question is a defect, not an optimization.

1. **Ask; do not infer.** Whenever a step says "ask the user", use your runtime's question tool if it has one (see mapping above); otherwise emit a concise plain-text question (numbered options the user can pick from). Never silently assume `All`, full coverage, latest API range, or a design-doc strategy. If the user did not answer, ask the next scope question.
2. **One wave per turn, then stop.** After asking each wave of questions (Step 0.5 decomposition, Step 1 scope, Step 3 highlights), **end the turn and wait** for the response. Do NOT proceed to source exploration, spec writing, or design writing in the same turn.
3. **The only pre-confirmation edits allowed** are the reversible registry bookkeeping in Step 0 (adding YAML entries, creating directories, regenerating index). If the FuncID mapping or feature split is ambiguous, ask before editing anything.

### Step 0: Registry registration (**mandatory pre-step**)

1. **Read** `specs/registry/functions.yaml` and `specs/registry/features.yaml` — these are the single source of truth for FuncID functional domains and FeatID feature specs respectively. **Do NOT read or edit `specs/index.md`** — it is generated output.
2. **Locate or create** the FuncID entry in `registry/functions.yaml`:
   - If the target functional domain already has an entry → confirm FuncID matches
   - If not → add a new entry with `id`, `l1`/`l2`/`l3` titles, `path`, `design` (null if no design.md yet), and `status: active` — maintain **FuncID ascending order** and confirm with the user
   - For new two-digit node IDs, prefer quotes (e.g. `'08'`) to prevent YAML number parsing
3. **Determine FeatID**:
   - If the user **did not specify** a concrete Feat scope (e.g. only said "补齐Toggle组件规格") → **jump to Step 0.5** for Feat decomposition analysis before assigning FeatIDs. Return here after user confirms the breakdown.
   - If the user named a specific Feat, or Step 0.5 has already produced a confirmed breakdown → look at `registry/features.yaml` entries for the target `func_id`, find the highest existing FeatID, assign the next one (Feat-NN). FeatIDs must be **contiguous** from Feat-01; do not skip numbers.
4. **Pre-register**: add a FeatID entry to `registry/features.yaml` with `func_id`, `id`, `title`, `spec` (path to the spec file or `null` for placeholder), and `status: Draft`
5. **Create directory** if the `path` in functions.yaml doesn't exist on disk yet
6. **Regenerate index**: run `python3 tools/generate_index.py` then `python3 tools/generate_index.py --check` to validate
   - **If `--check` fails**: read the error output — common causes are duplicate FuncIDs, non-contiguous FeatIDs, or YAML syntax errors (unquoted `08`/`09`). Fix the YAML and re-run. Do NOT proceed with a broken registry.
7. Proceed to Step 1 only after the registry is updated and check passes

### Step 0.5: Feat decomposition analysis (conditional)

**Trigger**: the user provides only a component or functional-domain name without specifying a concrete FeatID. Skip if the user named a specific Feat or the component has ≤ 5 public APIs.

**MANDATORY — READ ENTIRE FILE**: Read [`references/feat-decomposition.md`](references/feat-decomposition.md) completely before proceeding. It defines the API scan method, 5 decomposition heuristics, sizing guidelines, and the question format (tool or plain text).
**Do NOT load** other reference files at this step.

### Step 1: Locate target and clarify scope (multi-round Q&A)

1. Parse the user-provided feature path (e.g. `04-通用能力层/03-通用属性/01-布局属性`) → derive FuncID and map to the corresponding `specs/<func-domain>/` directory
2. If the directory does not exist yet, this feature is **unregistered** — create the directory (and parent functional-domain folders) and confirm the FuncID with the user
3. Check the target directory:
   - `design.md` exists → take the **incremental merge** path
   - `design.md` missing → take the **initial design + spec** path
4. **MANDATORY — READ ENTIRE FILE**: Before asking any scope questions, read [`references/qa-checklist.md`](references/qa-checklist.md) completely. It defines the question waves and option structures.
   **Do NOT load** `spec-template.md`, `design-doc-init.md`, or `design-doc-merge.md` at this step.
5. Ask the user to clarify the following dimensions (per "Questioning discipline"; **never ask everything at once — batch by dimension**):
   - **Sub-capability scope**: which sub-properties/APIs does this feature cover? (list candidates for the user to multi-select)
   - **Coverage breadth**: cover all setting forms (e.g. x/y, edges, localizedEdges)?
   - **API version range**: do API version differences need to be annotated?
   - **Design-doc strategy** (only when `design.md` already exists): incremental merge into existing chapters vs. new standalone chapters (**strongly prefer the former**)
6. **Stop after each wave and wait** for the response. Proceed to Step 2 only after scope is confirmed explicitly (per "Questioning discipline" — silence is not confirmation).

### Step 2: Source-code exploration (parallel agents)

Choose the exploration emphasis based on whether the feature is **external-facing** or **framework-internal**:

- **External API features** (ArkTS attributes, declarative methods): cross-verify implementation source against the **canonical SDK type definitions** (see "Conflict resolution" for the authority hierarchy). Typical lookup paths:
  - **Static API**: `interface/sdk-js/api/arkui/component/<name>.static.d.ets`
  - **Dynamic API**: `interface/sdk-js/api/@internal/component/ets/<name>.d.ts`
  - **Dynamic Modifier**: `interface/sdk-js/api/arkui/<Name>Modifier.d.ts`
- **Framework-internal capabilities** (layout pipeline, render flow, lifecycle, internal utilities): focus exclusively on the source code; SDK type definitions typically don't cover these

Use **multiple parallel Explore agents** to cover each implementation layer. Typical layers:
- JS bridge: `frameworks/bridge/declarative_frontend/jsview/js_view_abstract.cpp`
- API layer: `frameworks/core/components_ng/base/view_abstract.cpp`
- Property layer: `frameworks/core/components_ng/property/`, `layout/layout_property.cpp`
- Render layer: `frameworks/core/components_ng/render/`, `render/adapter/rosen_render_context.cpp`
- Layout algorithm: `frameworks/core/components_ng/layout/box_layout_algorithm.cpp`
- C-API: `interfaces/native/native_node.h`, `frameworks/core/interfaces/native/node/`

Focus areas: API version differences, storage location, property change flags (`PROPERTY_UPDATE_*`), mutual exclusion, RTL/localization handling, **and any external input that affects behavior** (parent-context state, system locale, screen density, theme).

**Fallbacks when exploration hits dead ends**:
- **Source path not found** (renamed/moved): try `grep -rn "<ClassName>Pattern\|<ClassName>Model" frameworks/` to locate the actual module, or ask the user
- **SDK `.d.ts` file missing**: fall back to `docs/sdk/*.md` but mark the API entry as "未经 d.ts 验证" in the spec's risks table
- **Layer has no matching code** (e.g. no C-API for this feature): skip that layer and note "C-API 未实现" in the spec

If the feature is too large for a single sweep (e.g. 10+ sub-properties or multi-layer overhaul), **split into sub-tasks** — generate one Feat-XX spec per cohesive sub-capability, share the same design.md baseline, and register all of them in the "后续 Task 拆分" table.

### Step 3: Highlight key findings, get confirmation

Present **3-7 non-obvious design decisions** to the user using this format:

| # | Finding | Source evidence | Why it matters for spec |
|---|---------|----------------|------------------------|
| 1 | e.g. padding stores in SafeAreaPadding, not PaddingProperty | layout_property.cpp:123 | Affects AC scope: must test SafeArea path |

Ask which findings should be emphasized in the spec (per "Questioning discipline"). **Stop after asking and wait** for the response before writing Step 4/5 documents. Selected items become inputs for ADRs, risks, and compatibility entries.

### Step 4: Generate the spec document

**MANDATORY — READ ENTIRE FILE**: Before writing any spec content, read [`references/spec-template.md`](references/spec-template.md) completely — the chapter skeleton has per-chapter content requirements that are NOT reproduced here.
**MANDATORY — READ ENTIRE FILE**: Also read [`references/static-scan-rules.md`](references/static-scan-rules.md) completely — it defines the automated-gate (spec_eval) constraints on user-story format, table headers, traceability closure, and source citations. Generated specs that violate them fail the CI gate even when the content is accurate.
**Do NOT load** `design-doc-init.md` or `design-doc-merge.md` at this step.

Write `specs/<func-domain>/Feat-XX-<name>-spec.md`. Required content:

- US (User Stories) + AC table (numbered AC-X.Y, each with WHEN/THEN format and 类型: 正常/异常/边界)
- Unified rule table (R-N IDs with type labels: 行为/边界/异常/恢复) — replaces the old FR/BR/EX/RC four-category split
- Rule quality: each rule must pass 5 checks (触发条件可复现, 预期行为可观测, 边界值已标注, 关联AC已填写, 无重叠冲突)
- Verification mapping (every AC has at least one verification means)
- API change analysis (ArkTS + C-API dual channel, with 开放范围/入参概要/返回值/错误码范围 columns)
- Interface specification (接口规格): per-API 接口定义 + 参数约束 + 行为场景 tables (L0 can write "N/A")
- Compatibility declaration (behavior differences listed by API version)
- Multi-device adaptation declaration (多设备适配声明: behavior differences by device type)
- Global feature impact (全局特性影响: accessibility, dark mode, multi-window, etc.)
- Behavior scenarios (Gherkin — use for L2+ complexity; L1 uses 接口规格→行为场景 table instead)
- Static-gate compliance: user stories as **作为/我想要/以便** three-line blocks; 验收追溯/验证映射/规则定义 exact table headers with full AC↔Rule↔VM closure (no ID ranges); every source citation a full repo-relative `path:start-end` verified in-bounds; no 待补充/TODO/TBD/待定 anywhere; self-audit checklist fully checked — details and the citation self-check procedure in `static-scan-rules.md`

### Step 5: Handle design.md (**critical step**)

Branch based on the design.md state detected in Step 1:

#### 5A. design.md **does not exist** → generate initial design document

**MANDATORY — READ ENTIRE FILE**: Read [`references/design-doc-init.md`](references/design-doc-init.md) completely before generating any content.
**Do NOT load** `design-doc-merge.md` at this step.

When the functional domain has no design doc, create one as the baseline before producing the spec.

Key points:
- Fixed filename `design.md`, written to `specs/<func-domain>/`
- Top-level chapters must follow the standard skeleton structure (see design-doc-init.md)
- Design ID format: `DESIGN-Func-<domain-numbers>` (e.g. `DESIGN-Func-04-03-01`)
- Must include **调用链层级分析** (layer-by-layer call chain scan from top to bottom — missing layers cause implementation rework)
- The current feature is the **first** Feat under this design — all ADRs / architecture diagrams / data models / detailed designs go **directly into the corresponding chapters** without `(Feat-XX)` suffixes (they're the baseline)
- Subsequent Feats use the 5B incremental-merge path

#### 5B. design.md **already exists** → incremental merge

**MANDATORY — READ ENTIRE FILE**: Read [`references/design-doc-merge.md`](references/design-doc-merge.md) completely before merging any content.
**Do NOT load** `design-doc-init.md` at this step.

New feature content **must never** open a new `## Feat-XX Detailed Design` chapter — merge each item into the corresponding existing chapter.

Merge checklist:
1. **Design metadata** — append new Feat-XX to the `Target Feature` field
2. **需求基线** — append new feature's goal to the supplementary notes
3. **Repos & modules** table — append new module rows
4. **调用链层级分析** table — append new layers or annotate existing rows with Feat-XX additional impact
5. **Key design decisions** table — append `ADR-FX-N` rows (right after existing ADRs)
6. **API 签名、Kit 与权限** — append new API entries with signature, Kit, d.ts location, permissions, SysCap
7. **构建系统影响** — append BUILD.gn / bundle.json changes
8. **Architecture diagram** — under the existing diagram, add a `#### XX Architecture Diagram (Feat-XX)` subsection
9. **Data model design** — under the existing data model, add a `#### XX Data Model (Feat-XX)` subsection
10. **Detailed design** — append `### <capability name>` subsections (same level as existing ones — do NOT open a new H2)
11. **Risks & open issues** table — append new risk rows
12. **后续 Task 拆分** table — append the new task row

### Step 6: Self-review and delivery

- Verify the spec file's H2/H3 structure is complete (cross-check against Feat-01's standard chapters)
- Verify design.md has no leftover standalone `## Feat-XX` chapters
- Run `grep -n "^## "` against design.md to confirm the top-level chapter sequence is correct
- **Update `specs/registry/features.yaml`**: change the FeatID entry status from `Draft` to `Baselined`
- If design.md was newly created, verify its path is set in the corresponding `registry/functions.yaml` entry (not `null`)
- **Regenerate and validate**:
  ```bash
  python3 tools/generate_index.py
  python3 tools/generate_index.py --check
  python3 tools/generate_site.py
  python3 tools/validate_specs.py
  ```
  If `--check` fails after status update, the most likely cause is a `spec:` path in `features.yaml` that doesn't match the actual filename on disk — fix and re-run.
  If `validate_specs.py` fails, read the reported file/path and repair the spec content, registry metadata, or generated index/source mismatch it identifies; then re-run `python3 tools/validate_specs.py` until it passes. Do not declare the spec workflow complete while validation errors remain.
- **Citation self-check (gate pre-flight)**: run the citation-resolution checker from the `spec-eval-optimize` skill (`scripts/check_citations.py`) over the generated spec + design with `ACE_ROOT` pointing at the current ace_engine checkout; fix every NOT-FOUND / OUT-OF-RANGE (see `static-scan-rules.md` §6.6). This mirrors the CI gate's REF-* rules — a spec that passes `validate_specs.py` can still fail the gate on unresolved citations.

- Verify every `design.md` on disk is registered in `functions.yaml` and every `Feat-*.md` on disk is registered in `features.yaml`

## Diagram rules

- **All diagrams must use Mermaid syntax** — Mermaid renders natively on most Markdown viewers.
- Diagram types: `graph TB` (layered architecture), `graph TD` (pipeline/flow), `sequenceDiagram` (cross-component timing), `subgraph` (containment/nesting).
- Keep diagrams **flat enough to render well** — avoid nesting subgraphs more than 2 levels deep. Use `<br/>` for multi-line labels inside nodes.
- Applies to both `design.md` (architecture diagrams, constraint pipeline, layout flow, paint rect flow) and `Feat-XX-spec.md` (if any diagrams are needed).

## Anti-patterns (forbidden)

❌ Opening a new `## Feat-XX 详细设计` top-level chapter in design.md — breaks the shared-baseline model: downstream tools expect one flat chapter list, standalone Feat chapters create duplicate structure and merge conflicts
❌ Naming first-Feat decisions `ADR-F1-N` — first Feat uses baseline `ADR-1, ADR-2, ...`; only subsequent Feats use `ADR-FX-N`
❌ Proposing fixes or improvements when source behavior is questionable — annotate as risk/note only ("the current implementation IS the spec")
❌ Skipping Feat decomposition when user provides only a component name — a monolithic spec for 10+ APIs becomes unmaintainable and blocks incremental SDD; always run Step 0.5 to propose a breakdown first
❌ Asking all scope questions in a single question-tool call — batch by dimension across 2-4 waves
❌ Writing spec content without reading the template — the chapter skeleton is non-negotiable
❌ Creating one design.md per Feat — one functional domain owns exactly one design.md shared by all Feats
❌ Inventing custom Design ID formats — must be `DESIGN-Func-XX-XX-XX`
❌ Skipping `## 不涉及项承接` or `## 设计审批` chapters in design.md
❌ Using ASCII box art for diagrams — all diagrams must use Mermaid syntax
❌ Silently reconciling SDK-vs-source discrepancies — the deviation must be visible in both spec and risks table
❌ Inferring API signatures from internal C++ source, JS bridge files, or knowledge-base markdown instead of reading the canonical `.d.ts` / `.d.ets` / `.static.d.ets` files under `interface/sdk-js/api/` — internal representations often diverge from the public contract (different parameter names, extra overloads, missing deprecation marks), producing specs that mislead downstream consumers
❌ Hand-editing `specs/index.md` — it is generated output; edit `registry/functions.yaml` and `registry/features.yaml` instead, then run `python3 tools/generate_index.py`
❌ Skipping `python3 tools/generate_index.py --check` before declaring Step 6 complete
❌ Skipping `python3 tools/validate_specs.py` before declaring Step 6 complete, or reporting completion without fixing validation errors
❌ Writing user stories as English "As a / I want / So that" bullets — the scanner requires the three bolded Chinese lines **作为**/**我想要**/**以便** in order (SPEC-STRUCT-USER-STORY-001)
❌ Emitting the 验收追溯 header with `AC` instead of the exact `AC编号 | 关联规则 | 关联 Task | 验证方式 | 证据` — a non-standard header also silently disables traceability checking, deferring errors to the semantic stage
❌ Writing ID ranges (`AC-1.1~1.5`, `R-1~5`) in any table cell — always enumerate explicitly (TRACE-RANGE-ID-001)
❌ Leaving rules unlinked in the 验收追溯 关联规则 column, or ACs without a 验证映射 row — orphan rules/ACs are gate errors
❌ Citing source files by bare basename (`pipeline_context.cpp:100`) or partial prefix (`adapter/rosen_render_context.cpp`) — always full repo-relative paths (REF-AMBIGUOUS/REF-NOT-FOUND-001)
❌ Replacing only one endpoint of a cited line range when updating numbers — inverted ranges like `1290-1125` are gate errors; update `start-end` pairs together
❌ Leaving `待补充`/`TODO`/`TBD`/`待定` anywhere in a Baselined spec (including VM cells and quoted notes), or emitting unchecked `[ ]` self-audit items (HYGIENE-*001)
❌ Merging ADR IDs in any 决策 ID table cell (`ADR-1/ADR-2（…）`) — each row references exactly one declared ADR ID (DESIGN-STRUCT-ADR-ID-001)

## Conflict resolution

When source code behavior and SDK type definitions disagree:

1. **SDK type definition is the contract** for external APIs — the `.d.ts` / `.d.ets` / `.static.d.ets` files under `interface/sdk-js/api/` define the authoritative API surface. Document the SDK-defined behavior in the spec's API chapter
2. **Source deviation is a risk** — add a row to the spec's compatibility / risks table: "Source implements X, SDK defines Y"
3. **Never silently reconcile** — the discrepancy must be visible to downstream SDD consumers
4. For **framework-internal** capabilities, source code IS the truth — no SDK cross-check needed

## Freedom calibration

- **Format & structure** → zero freedom: chapter skeleton, ID formats, file naming, merge mapping are all fixed — deviation produces invalid output
- **Exploration & analysis** → high freedom: choose agents, layers, and depth based on feature complexity
- **Scope & emphasis** → user-driven: ask in waves, let the user decide breadth and highlights

## Hard constraints

- **Implementation IS the spec**: if source behavior is questionable, write a risk/note — do NOT propose fixes
- **All claims need file:line references**: every assertion must trace back to ace_engine source
- **APIs must be SDK-verified**: for external APIs, read the canonical `.d.ts` / `.d.ets` / `.static.d.ets` files — see "Conflict resolution" for the full authority hierarchy. Framework-internal capabilities don't need SDK cross-check.
- **Incremental first**: when design.md exists, never open a new `## Feat-XX` top-level chapter
- **No fabricated ACs**: every AC must map to existing source behavior or tests
- **Don't over-batch questions**: ask in waves — scope first, then strategy, then highlight confirmation
- **Cover every external input**: parent state, system locale, density/scale, theme, API version, lifecycle stage — anything that can change behavior must be enumerated, especially anything that could become a future **compatibility risk**
- **Split large features into sub-tasks**: if scope grows beyond a single coherent spec, generate multiple Feat-XX specs sharing one design.md
- **Feat decomposition before registration**: when the user doesn't specify a concrete Feat, always run Step 0.5 to scan the API surface and propose a breakdown — never default to a single monolithic Feat for components with > 5 APIs
- **Spec consumers are the SDD flow**: downstream SDD flow reads these specs to plan incremental changes — be exhaustive on observable behavior and version differences, since omissions become silent regressions
