# Static-scan gate rules (spec_eval compliance)

The specs repo runs an automated evaluator (`tools/spec_eval`, aka the "static scan" / CI gate) over every generated spec. These rules are distilled from real CI findings across multiple Function fixes. **A generated spec must pass every rule below before delivery** — the CI gate re-runs them on the PR and any new finding counts as a gate error.

Rule IDs covered: SPEC-STRUCT-USER-STORY-001, SPEC-STRUCT-TABLE-FIELD-001, SPEC-STRUCT-AC-TYPE-001, SPEC-STRUCT-RULE-TYPE-001, TRACE-RULE-ORPHAN-001, TRACE-AC-NO-VM-001, TRACE-AC-NO-RULE-001, TRACE-RANGE-ID-001, REF-AMBIGUOUS-001, REF-NOT-FOUND-001, REF-LINE-RANGE-001, REF-ABSOLUTE-PATH-001, REF-DISALLOWED-SOURCE-001, HYGIENE-PLACEHOLDER-001, HYGIENE-UNCHECKED-AUDIT-001, DESIGN-STRUCT-ADR-ID-001. Rule families covered here: `SPEC-STRUCT-*` (structure), `TRACE-*` (traceability), `REF-*` (source citations), `HYGIENE-*` (placeholders), `DESIGN-STRUCT-*` (design.md structure). Format-level rules (chapter skeleton, ID formats) live in `spec-template.md` and `design-doc-init.md` — this file covers the scan-facing constraints only.

## 1. User stories (SPEC-STRUCT-USER-STORY-001)

Each `### US-N` block must contain **exactly three lines, in this order, non-empty**, immediately after the heading and before the AC table:

```
**作为** <role>
**我想要** <capability>
**以便** <value>
```

- The scanner matches `^\s*\*\*(作为|我想要|以便)\*\*\s*(.+?)\s*$` per line and requires the sequence 作为→我想要→以便 with no duplicates.
- English "As a / I want / So that" bullet lists **do not match** — always emit the three bolded Chinese lines.
- Extra bolded field lines (e.g. a second **作为**) break the order check.

## 2. Tracked tables — exact headers (SPEC-STRUCT-TABLE-FIELD-001)

Four tables are structure-checked. Use these exact header strings, character for character:

| Table | Exact header |
|-------|--------------|
| 验收追溯 | `| AC编号 | 关联规则 | 关联 Task | 验证方式 | 证据 |` |
| 规则定义 | `| 规则ID | 类型 | 触发条件 | 预期行为 | 边界/约束 | 关联AC |` |
| 验证映射 | `| 编号 | 对应规格项 | 验证方式 | 验证重点 |` |
| 用户故事 AC table | `| AC编号 | 验收标准 | 类型 |` |

- `AC` instead of `AC编号` is a finding; a non-standard header also **disables** traceability checking for the whole document (errors surface later as semantic findings instead).
- Delta table (本次变更范围): every table header must be exactly `| 类型 | 内容 | 说明 |` with 类型 ∈ {ADDED, MODIFIED, REMOVED}.

## 3. Traceability closure (TRACE-* family)

Once the standard headers are present, the scanner validates closure. Build the mapping **complete at generation time**:

- **TRACE-RULE-ORPHAN-001**: every rule in 规则定义 must appear in the 验收追溯 table's 关联规则 column of at least one row. Generate the mapping AC↔Rule fully — do not leave rules unlinked.
- **TRACE-AC-NO-VM-001**: every AC must appear in at least one 验证映射 row's 对应规格项.
- **TRACE-AC-NO-RULE-001**: every AC must be linked from at least one rule (规则定义 关联AC column) or trace row.
- Fill the rule table's 关联AC column for **every** rule — `—` is only acceptable when the same rule is linked via a trace row.

### ID ranges are forbidden in tables (TRACE-RANGE-ID-001)

Inside **any** table cell, never write `AC-1.1~1.5`, `R-1~12`, `AC-3.1..3.4`, or `AC-1.1~AC-1.3` style ranges — always enumerate explicitly:

```
❌ | AC-1.1~1.5 | R-1~5 | ...
✅ | AC-1.1, AC-1.2, AC-1.3, AC-1.4, AC-1.5 | R-1, R-2, R-3, R-4, R-5 | ...
```

Both abbreviated (`~1.5`) and full-form (`~AC-1.3`) ranges are flagged in tracked tables; abbreviated forms are flagged in **any** table (including 架构约束 / 全局特性影响). Enumerate everywhere — it is always safe.

## 4. Enum fields (SPEC-STRUCT-AC-TYPE-001 / SPEC-STRUCT-RULE-TYPE-001)

- AC 类型 ∈ {正常, 异常, 边界, 恢复}
- Rule 类型 ∈ {行为, 边界, 异常, 恢复}

## 5. Placeholders & audit checklist (HYGIENE-PLACEHOLDER-001 / HYGIENE-UNCHECKED-AUDIT-001)

- A Baselined spec must contain **no** `待补充` / `TODO` / `TBD` / `待定` anywhere — including VM cells, notes, and quoted text. For not-yet-existing tests write "现无专用 ut；规划于 … 新增（测试补录任务）" instead.
- The Spec 自审清单 must have **every item checked** (`[x]`) — unchecked `[ ]` items are findings. Only check items that are actually true after generation.
- Recognized self-audit lines are exempt from the placeholder scan, but the checklist itself must still be fully checked.

## 6. Source citations (REF-* family) — the highest-churn area

Every `path` or `path:start-end` looking token in a line may be parsed as a citation and **resolved against the ace_engine repo root**. Rules:

### 6.1 Always use full repo-relative paths

```
❌ `pipeline_context.cpp:100`        → REF-AMBIGUOUS (multiple copies in repo)
❌ `adapter/rosen_render_context.cpp:564` → REF-NOT-FOUND (incomplete prefix)
❌ `adapter/rosen_render_context.cpp`（BUILD.gn 内的相对源码路径） → REF-NOT-FOUND
✅ `frameworks/core/pipeline_ng/pipeline_context.cpp:100`
✅ `frameworks/core/components_ng/render/adapter/rosen_render_context.cpp:564`
```

Prefix rules: paths starting with `frameworks/`, `interfaces/`, `adapter/`, `test/`, `specs/` are parsed **even without a file extension** and must resolve to a real file or directory. Relative source paths quoted from a BUILD.gn `sources` list must be expanded to full repo paths.

### 6.2 Backtick polarity (easy to get backwards)

| Token form | Parsed as citation? |
|------------|--------------------|
| Directory-like token (`adapter/preview`, has `/`, no extension) | **Always** — backticks make no difference; must resolve to an existing directory |
| File-like token **with** line ranges (`x.cpp:100-110`) | **Always** |
| File-like token without ranges, **fully wrapped in backticks** (`` `x.h` ``) | **Yes** — the file must exist; backticks make it authoritative, not exempt |
| File-like token without ranges, bare in prose (`x.h`) | **No** — ignored |

So: a backticked file path is a **stronger** claim, not an exemption. If you mention a file without wanting it validated, write it bare; if you backtick it, verify it exists.

### 6.3 Paired line ranges (REF-LINE-RANGE-001)

Cite ranges as complete `start-end` pairs verified against the **current** file. Bulk-renumbering that replaces only one endpoint produces inverted ranges (`1290-1125`) — a gate error. When a function moves, update both endpoints together.

### 6.4 Line numbers must match current source

Line numbers drift constantly (master moves between generation and CI evaluation). At generation time:

1. Locate every cited symbol with `grep -n` and cite the **current** definition range (template/class/group start→end), not numbers from memory or older docs.
2. Verify each citation resolves in-bounds **against the ace_engine checkout that CI will freeze** (see verification below).
3. For cross-repo references use non-parsed placeholders: `<ARKUI_X_ROOT>/...`, `<OH_ROOT>/...` — tokens starting with `<`, `{`, `*` are never parsed.

### 6.5 Other citation rules

- `x.h/cpp` combined extensions expand to `x.h` and `x.cpp` — safe to write, both must resolve.
- Mermaid fenced code blocks are **skipped** by the parser — citations inside diagrams are not validated (but keep them accurate for readability).
- SDK declarations: cite as `interface/sdk-js/api/...` full paths — they resolve against the SDK checkout, not ace_engine.
- No absolute paths (`/home/...`) — REF-ABSOLUTE-PATH-001.
- Generated/site copies (`site/`, `out/`) are disallowed as evidence — REF-DISALLOWED-SOURCE-001.

### 6.6 Citation self-check before delivery

Run a citation-resolution pass over the generated spec + design before Step 6:

1. Extract every `path[:ranges]` token (same rules as above, skip mermaid, skip `<`/`{`/`*` prefixed tokens, expand `x.h/cpp`).
2. Resolve each against the ace_engine checkout: directories pass; files validate every range `1 ≤ start ≤ end ≤ line_count`.
3. Fix every NOT-FOUND / OUT-OF-RANGE before delivery. (A ready-made checker script ships with the `spec-eval-optimize` skill: `scripts/check_citations.py`, runnable as `python3 check_citations.py <spec.md> <design.md>` with `ACE_ROOT` pointing at an ace_engine checkout.)

## 7. design.md structure (DESIGN-STRUCT-ADR-ID-001 / DESIGN-STRUCT-H2 / DESIGN-STRUCT-ID)

- ADR IDs: `ADR-1, ADR-2, ...` for the baseline Feat; `ADR-FX-N` for later Feats — already covered by the skill's anti-patterns. **Additionally**: in **any** table with a 决策 ID column (including a newly added ADR 验证入口 table), each row must reference exactly **one** declared ADR ID — merged IDs like `ADR-1/ADR-2（三层可插拔）` are findings. Split merged rows.
- design.md must not contain placeholder text either (Baselined design is scanned the same way).
- H2 chapter sequence and Design ID format rules live in `design-doc-init.md`.

## 8. Contract-writing discipline (semantic-findings prevention)

The static gate only catches structure/citations; the downstream semantic evaluator additionally flags **contract drift**. Prevent it at generation time:

1. **Verify behavioral claims against current source** — the implementation IS the spec, and "current" means the revision CI will freeze. A claim written from memory or an older revision (e.g. "X 阻止 RequestFrame" when the real gate is a three-condition check with a background quota) becomes a CONTRADICTED finding.
2. **Distinguish verified vs reference paths** — claims citing files in another repo (ArkUI-X) must use the `<ARKUI_X_ROOT>` placeholder and be marked as reference evidence; do not present them as verified in this repo.
3. **Never fabricate execution records** — no invented "passed/failed" results. Express verifiability as executable commands + expected assertions (e.g. `gn ls out/<product>/ //.../<target>` 解析成功).
4. **状态机/门控/恢复类描述** must enumerate the real branches (quota exceptions, detached-window paths, disconnect behavior) — partial state machines are the most common CONTRADICTED source.
