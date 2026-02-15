# OpenClaw Template Export/Import Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a portable, safe export/import system for OpenClaw setups that shares instructions, skills, and extensions without exporting OAuth/device/channel secrets.

**Architecture:** Add two CLI commands, `templates export` and `templates import`, backed by a manifest-driven template format. Export sanitizes config, extracts env placeholders, and packages selected workspace/config components. Import presents selectable components, applies safe merge rules, reinstalls installable artifacts, and prints onboarding follow-up steps.

**Tech Stack:** TypeScript, OpenClaw CLI command framework, config schema hints/redaction helpers, Node fs/path, existing skills/hooks/plugins install APIs.

---

### Task 1: Define template format and boundaries

**Files:**
- Create: `docs/template-format.md`
- Create: `src/templates/types.ts`
- Test: `src/templates/types.test.ts`

**Step 1: Write failing tests for format validation**
- Assert manifest version, component flags, and required paths.

**Step 2: Run tests to verify failure**
- Run: `pnpm test src/templates/types.test.ts`

**Step 3: Implement minimal manifest/types parser**
- Add `TemplateManifest`, `ExportSelection`, `ImportSelection`, and validation helpers.

**Step 4: Re-run tests to pass**
- Run: `pnpm test src/templates/types.test.ts`

**Step 5: Commit**
- `git add docs/template-format.md src/templates/types.ts src/templates/types.test.ts`
- `git commit -m "feat: define portable template manifest for setup sharing"`

### Task 2: Implement config sanitization and env extraction

**Files:**
- Create: `src/templates/sanitize-config.ts`
- Create: `src/templates/env-example.ts`
- Test: `src/templates/sanitize-config.test.ts`

**Step 1: Write failing tests covering sensitive replacement**
- Cover `skills.entries.*.apiKey`, `hooks.internal.entries.*.env.*`, `plugins.entries.*.config.*token*`, and generic sensitive paths from schema hints.

**Step 2: Run tests to verify failure**
- Run: `pnpm test src/templates/sanitize-config.test.ts`

**Step 3: Implement sanitizer**
- Preserve existing `${VAR}` references.
- Replace literal sensitive values with `${OPENCLAW_<KEY>}` placeholders.
- Collect keys into deterministic `.env.example` output.

**Step 4: Re-run tests to pass**
- Run: `pnpm test src/templates/sanitize-config.test.ts`

**Step 5: Commit**
- `git add src/templates/sanitize-config.ts src/templates/env-example.ts src/templates/sanitize-config.test.ts`
- `git commit -m "feat: sanitize config and generate env example for templates"`

### Task 3: Implement export component selection and packaging

**Files:**
- Create: `src/cli/templates-cli.ts`
- Create: `src/templates/export.ts`
- Create: `src/templates/export-select.ts`
- Test: `src/templates/export.test.ts`

**Step 1: Write failing tests for selectable export**
- Validate defaults = export all supported components.
- Validate selecting bootstrap subset (e.g., AGENTS.md only, exclude SOUL.md).
- Validate nested workspace folders (tools, scripts, custom dirs) are included when selected.

**Step 2: Run tests to verify failure**
- Run: `pnpm test src/templates/export.test.ts`

**Step 3: Implement exporter**
- Interactive multiselect for components and bootstrap files.
- Package only: config (sanitized), skills, extensions metadata/artifacts, instructions/workspace files selected.
- Explicitly exclude devices/channels OAuth/credentials/session/runtime state.

**Step 4: Re-run tests to pass**
- Run: `pnpm test src/templates/export.test.ts`

**Step 5: Commit**
- `git add src/cli/templates-cli.ts src/templates/export.ts src/templates/export-select.ts src/templates/export.test.ts`
- `git commit -m "feat: add interactive template exporter with selective components"`

### Task 4: Implement import selection and safe merge/apply

**Files:**
- Create: `src/templates/import.ts`
- Create: `src/templates/import-merge.ts`
- Test: `src/templates/import.test.ts`

**Step 1: Write failing tests for import behavior**
- Merge mode default.
- Optional replace mode.
- Selection-based apply (import skills + AGENTS.md only).

**Step 2: Run tests to verify failure**
- Run: `pnpm test src/templates/import.test.ts`

**Step 3: Implement importer**
- Backup target config/workspace before mutation.
- Merge selected sections into `.openclaw/openclaw.json`.
- Copy selected workspace/instruction files.
- Rebuild `.env.example` and missing-key report.

**Step 4: Re-run tests to pass**
- Run: `pnpm test src/templates/import.test.ts`

**Step 5: Commit**
- `git add src/templates/import.ts src/templates/import-merge.ts src/templates/import.test.ts`
- `git commit -m "feat: add selective template importer with safe merge"`

### Task 5: Reinstall hooks/plugins from portable install records

**Files:**
- Modify: `src/templates/import.ts`
- Create: `src/templates/install-replay.ts`
- Test: `src/templates/install-replay.test.ts`

**Step 1: Write failing tests for install replay**
- npm sources reinstalled from `spec`.
- local/path sources emit actionable warnings and skip by default.

**Step 2: Run tests to verify failure**
- Run: `pnpm test src/templates/install-replay.test.ts`

**Step 3: Implement replay logic**
- Reinstall plugins/hooks by source type.
- Strip/ignore absolute install paths from template.

**Step 4: Re-run tests to pass**
- Run: `pnpm test src/templates/install-replay.test.ts`

**Step 5: Commit**
- `git add src/templates/import.ts src/templates/install-replay.ts src/templates/install-replay.test.ts`
- `git commit -m "feat: replay portable plugin and hook installs during import"`

### Task 6: UX polish and onboarding follow-up messaging

**Files:**
- Modify: `src/templates/export.ts`
- Modify: `src/templates/import.ts`
- Test: `src/templates/import.test.ts`

**Step 1: Write failing tests for final guidance output**
- Validate summary includes selected items, skipped secrets, missing env vars, and next steps.

**Step 2: Run tests to verify failure**
- Run: `pnpm test src/templates/import.test.ts`

**Step 3: Implement final messaging**
- Print: copy `.env.example` to `.env`, fill keys, run `openclaw onboard` and `openclaw doctor`.

**Step 4: Re-run tests to pass**
- Run: `pnpm test src/templates/import.test.ts`

**Step 5: Commit**
- `git add src/templates/export.ts src/templates/import.ts src/templates/import.test.ts`
- `git commit -m "chore: add onboarding-oriented guidance to template workflows"`

### Task 7: End-to-end verification and docs

**Files:**
- Create: `docs/templates.md`
- Create: `src/templates/e2e/templates-flow.e2e.test.ts`

**Step 1: Write failing e2e scenario**
- Export from sample setup with `.openclaw` state dir in project root, then import into fresh setup and verify expected files/config.

**Step 2: Run e2e test to verify failure**
- Run: `pnpm test src/templates/e2e/templates-flow.e2e.test.ts`

**Step 3: Implement missing glue from failing assertions**
- Fix edge cases discovered in e2e (path normalization, selection defaults, env key dedupe).

**Step 4: Run full targeted verification**
- Run:
  - `pnpm test src/templates/**/*.test.ts`
  - `pnpm test src/templates/e2e/templates-flow.e2e.test.ts`

**Step 5: Commit**
- `git add docs/templates.md src/templates/e2e/templates-flow.e2e.test.ts`
- `git commit -m "docs: add template export/import guide and e2e coverage"`
