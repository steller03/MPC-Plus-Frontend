# MPC Data Dashboard — Code Review Report

## Executive Summary

The MPC Plus Dashboard is a well-architected Next.js 16 / React 19 / TypeScript application that demonstrates strong engineering fundamentals for a senior capstone project. The team has made thoughtful decisions around layered architecture (models, transformers, services, hooks, components, pages), centralized constants, React Context for cross-cutting state, and a genuinely clever calendar prefetching strategy. The DOC factor calculation is mathematically correct, the domain models faithfully mirror the OpenAPI specification, and the approval modal's "visit before approve" pattern shows real clinical awareness. There is a lot to be proud of here.

That said, four critical issues must be resolved before this application can be used in a clinical setting. The most severe is a `toCamelCase` key-conversion function that silently destroys geometry metric status dictionary keys, causing every geometry check to display as PASS regardless of the backend's actual determination. This is compounded by a pervasive fail-open pattern where missing or malformed status fields default to PASS rather than UNKNOWN. Together, these mean that a linear accelerator with failing geometry checks would appear green across the board. Additionally, the authentication system is entirely mocked (every user is "Stephen" with Admin privileges), which voids the approval audit trail, and the DOC factor workflow lacks division-by-zero guards and range validation. There is also zero test coverage anywhere in the project.

The good news is that all of these issues are fixable within the remaining development window. The architecture is clean enough that fixes can be targeted without major refactoring. The team should prioritize the four critical clinical/security issues in Week 1, then add tests and polish through Weeks 2-4. The recommended development plan below provides a realistic path to a state that could support supervised clinical evaluation. A supervising physicist should review the Must-Fix checklist items before granting any go-ahead for production use.

Overall, this is an impressive capstone effort with a solid foundation. The issues identified are typical of an application transitioning from prototype to production — the team has built the right structure and now needs to harden it for clinical deployment.

## Quick Stats
- Total findings: 32
- Critical: 4 | Important: 10 | Moderate: 8 | Minor: 10
- Positive callouts: 7

## Must-Fix Before Clinical Use

1. **Implement real authentication** — Replace the hardcoded mock user in `lib/api.ts:fetchUser()` with actual identity verification (JWT via the backend `/login` endpoint or Supabase Auth). Every approval is currently attributed to "Stephen" with no identity proof. *(C1)*
2. **Fix `toCamelCase` destroying geometry `metricStatuses` dictionary keys** — The recursive key conversion in `lib/api.ts:toCamelCase()` converts dictionary keys inside `metricStatuses`, causing all geometry status lookups to return `undefined` and default to PASS. *(C2)*
3. **Change fail-open defaults from PASS to UNKNOWN** — In `lib/transformers/resultTransformers.ts`, every `|| 'pass'` and `|| 'PASS'` fallback must become `|| 'unknown'`, with a distinct visual indicator in the UI. *(C3)*
4. **Add division-by-zero guard and range validation to DOC factor** — In `components/settings/DocFactorSettings.tsx`, guard against `relOutput === 0` and warn when the computed factor is outside a reasonable range (e.g., 0.5 to 2.0). *(C4)*
5. **Apply `toCamelCase` consistently to all REST API responses** — Several API functions (`fetchMachines`, `fetchDocFactors`, `fetchUpdates`, `fetchResults`, `fetchBeamTypes`) skip the key conversion, risking undefined property access when the backend returns PascalCase. *(I3)*
6. **Add units to metric value displays** — Update `formatMetricValue()` in `resultTransformers.ts` so beam output/uniformity show `%` and center shift shows `mm`. *(I4)*
7. **Add at least unit tests for `resultTransformers.ts`** — This file contains the pass/fail display logic and DOC factor arithmetic that directly affects clinical decisions. Even 15-20 focused tests would provide a meaningful safety net. *(I1)*

## Recommended Development Plan (4 Weeks)

### Week 1: Critical Fixes
- **[Day 1-2]** Fix `toCamelCase` to skip dictionary-valued fields like `metricStatuses`, OR normalize lookup keys in `resultTransformers.ts` to match the post-conversion casing. Verify with real backend data. (`lib/api.ts` lines 14-34, `lib/transformers/resultTransformers.ts` lines 131-314)
- **[Day 2]** Change all `|| 'pass'` / `|| 'PASS'` fallbacks to `|| 'unknown'` in `resultTransformers.ts` (lines 79, 94, 101, 111, 145). Add an "Unknown" status badge style (gray/question-mark) in `MetricTable.tsx` and `CheckGroup.tsx`.
- **[Day 3]** Add division-by-zero guard in `DocFactorSettings.tsx` (line 52-53). Add range validation warning when computed DOC factor is outside 0.5-2.0. Fix `relOutput: b.rel_output ?? 0` on `api.ts` line 641 to use `null` instead of `0`.
- **[Day 3-4]** Apply `toCamelCase` uniformly — either move it into `safeFetch()` so all REST responses are normalized, or audit each API function to ensure it is called. (`lib/api.ts` — `fetchMachines` line 63, `fetchDocFactors` line 475, `fetchUpdates` line 84, `fetchResults` line 106, `fetchBeamTypes` line 142)
- **[Day 4-5]** Begin authentication integration: at minimum, add a prominent "DEMO MODE — No Authentication" banner when `fetchUser()` returns the mock. Ideally, start wiring up the backend `/login` endpoint or Supabase Auth.
- **[Day 5]** Remove duplicate `searchParams.set` calls (`api.ts` lines 178-179, 288-289). Verify API endpoint name (`/beams/accept` vs `/beams/approve`) with backend team.

### Week 2: Important Fixes
- **[Day 1-2]** Set up Vitest. Write unit tests for: `mapBeamsToResults()`, `mapGeoCheckToResults()`, `formatMetricValue()`, `toCamelCase()`, `getDefaultDomainForMetric()`. Aim for 20-30 tests covering edge cases (null values, missing thresholds, zero relOutput, empty metricStatuses).
- **[Day 2-3]** Set up GitHub Actions CI: `npm run lint`, `npx tsc --noEmit`, `npm run build`, `npm test` on every PR.
- **[Day 3]** Add units to metric displays: update `formatMetricValue()` conditions to match actual metric names (`'output'` and `'uniformity'` for `%`, `'center shift'` for `mm`). Add unit labels to DOC factor form (expected measurement units, calibration conditions).
- **[Day 4]** Fix approval workflow: add a confirmation dialog when approving results that include FAIL items. Replace `alert()` calls with Radix Dialog or toast notifications. (`result-detail/page.tsx` lines 290-323, 366; `DocFactorSettings.tsx` line 210)
- **[Day 5]** Fix graph same-day overwrite: in `graphService.ts` lines 104-121, either average same-day values or use the latest and annotate the data point with a count. Add security headers to `next.config.ts` (X-Frame-Options, CSP, HSTS).

### Week 3: Polish & Hardening
- **[Day 1-2]** Split `api.ts` into domain-specific modules (`lib/api/beams.ts`, `lib/api/geochecks.ts`, `lib/api/thresholds.ts`, etc.). Consolidate duplicate `Threshold` interface into `models/Threshold.ts`.
- **[Day 2]** Replace `any[]` with proper types in `graphService.ts` and `useGraphData.ts`. Remove dead code: `API_CONSTANTS`, unused imports in `useResultDetailData.ts`, non-functional button handlers.
- **[Day 3]** Fix calendar color ambiguity: differentiate "pending approval" from "warning" (e.g., use blue/gray for pending). Fix dynamic Tailwind class on results/page.tsx line 584.
- **[Day 4]** Accessibility pass: add `role="grid"` to calendar, `aria-label` to interactive elements, keyboard navigation for calendar cells. Add shape differentiation (not just color) for pass/fail dots.
- **[Day 5]** Extract duplicated report generation logic into a `useReportGeneration` hook. Extract `formatDate` into a shared utility. Remove ~50 console.log statements or gate them behind `process.env.NODE_ENV`.

### Week 4: Testing, Documentation & Release Prep
- **[Day 1-2]** Write component tests for `GraphSection`, `MetricTable`, `DocFactorSettings` using React Testing Library. Add at least one integration test exercising the full data flow (fetch -> transform -> display).
- **[Day 2-3]** Create `.env.example` with all required environment variables documented. Write `README.md` with: project overview, prerequisites, setup instructions, architecture overview, screenshots.
- **[Day 3-4]** Add `LICENSE` file (verify with advisor — MIT or Apache 2.0 typical for open-source). Create `CONTRIBUTING.md` with coding standards, branch strategy, PR process.
- **[Day 4-5]** Final QA: test all critical paths with real (or realistic mock) data. Verify auth integration end-to-end. Document known limitations. Tag a release candidate.

## Impressive Work

1. **Clean layered architecture** (`models/`, `lib/transformers/`, `lib/services/`, `hooks/`, `components/`, `constants/`) — The separation of concerns makes the codebase navigable and each layer independently testable. This is professional-grade project structure. *(Agents 1, 4)*

2. **ThresholdContext with `getThreshold()` lookup** (`lib/context/ThresholdContext.tsx`) — Using React Context to fetch thresholds once at the root and provide a clean lookup API to all components avoids prop-drilling and redundant API calls. The `refreshThresholds()` hook for the settings page is well-designed. *(Agents 1, 4)*

3. **Intelligent calendar prefetching** (`app/results/page.tsx`, lines 267-306) — Prefetching +/- 3 neighboring months with `fetchingRef` deduplication and a results cache makes month navigation feel instant. This is thoughtful UX engineering. *(Agents 1, 4)*

4. **Correct DOC factor mathematics with backend as source of truth** (`components/settings/DocFactorSettings.tsx`, `lib/transformers/resultTransformers.ts`) — The formula `DOC = msdAbs / mpcRel` is correct for single-point cross-calibration. The frontend preview is display-only; the stored factor is computed server-side. This is the right architecture for safety-critical calculations. *(Agent 2)*

5. **Approval modal requires viewing all items** (`app/result-detail/page.tsx`, line 563) — Tracking `approvalVisitedIndices` and disabling the Approve button until every item has been viewed prevents drive-by approvals. This shows clinical safety awareness. *(Agent 4)*

6. **DocFactorSettings component with progressive disclosure** (`components/settings/DocFactorSettings.tsx`) — This 512-line self-contained component demonstrates excellent encapsulation: guided multi-step form, live-calculated preview, full CRUD operations. It is a model for how the other settings sections should be structured. *(Agent 4)*

7. **TypeScript models faithfully mirror the OpenAPI spec** (`models/` directory) — Field names, types, and optionality align with the API schema. The `GeoCheck` model comprehensively covers 30+ measurement fields. This reduces frontend-backend integration bugs. *(Agent 1)*

## Detailed Findings

### CRITICAL

#### C1: No Authentication or Authorization — Mock User Bypasses All Identity Verification
- **Category:** Security / Regulatory Compliance
- **Location:** `mpc-plus/lib/api.ts`, lines 128-135; `mpc-plus/app/result-detail/page.tsx`, lines 290-323
- **Source:** Agents 1, 3, 4
- **Issue:** The `fetchUser()` function unconditionally returns `{ id: 'mock-user-stephen', name: 'Stephen', role: 'Admin' }`. There is no login flow, no session management, no JWT token exchange, and no credential verification anywhere in the frontend. Every user is automatically treated as an admin named "Stephen." The approval workflow sends this mock name as a plain client-supplied string (`approvedBy: user.name || user.id`) to the backend, meaning anyone can forge any approver identity. The Supabase fallback path performs direct database writes (`.update()` on beams and geochecks tables) using only the publishable anon key, with no evidence of Row Level Security enforcement. The OpenAPI spec (`api.yaml` lines 1302-1309) defines a `bearerAuth` JWT security scheme, but `safeFetch()` never sends an `Authorization` header.
- **Clinical/Production Impact:** In a clinical environment, regulatory frameworks (21 CFR Part 11 for electronic signatures) require that approvals be linked to verified, unique individuals. Currently, there is no way to determine who actually approved a machine check. Any person with network access to the application URL can approve radiation therapy QA results. This completely undermines the approval audit trail.
- **Recommended Fix:**
  1. Integrate with the backend `/login` endpoint (defined in `api.yaml` lines 260-294) to obtain a JWT token.
  2. Store the token securely (httpOnly cookie preferred over localStorage).
  3. Inject the token via `Authorization: Bearer <token>` in `safeFetch()`.
  4. Remove `approvedBy` from the client request body — the backend should derive the approver identity from the authenticated session.
  5. Add role-based access control so only qualified physicists can approve.
  6. As an interim measure, add a prominent "DEMO MODE" banner and block approval actions when authentication is not configured.
  ```typescript
  // Minimum interim fix for fetchUser:
  export const fetchUser = async () => {
    if (API_BASE) {
      try {
        return await safeFetch(`${API_BASE.replace(/\/$/, '')}/login/me`);
      } catch { return null; }
    }
    if (supabase) {
      const { data: { user }, error } = await supabase.auth.getUser();
      if (error || !user) return null;
      return { id: user.id, name: user.user_metadata?.name, role: user.user_metadata?.role };
    }
    console.warn('⚠ DEMO MODE: No authentication configured');
    return null;
  };
  ```
- **Estimated Effort:** Large (authentication is a multi-component feature touching login UI, session management, token injection, and route protection)

---

#### C2: `toCamelCase` Destroys Geometry `metricStatuses` Dictionary Keys — All Geometry Statuses Silently Default to PASS
- **Category:** Clinical Correctness
- **Location:** `mpc-plus/lib/api.ts`, lines 14-34 (`toCamelCase`); `mpc-plus/lib/transformers/resultTransformers.ts`, lines 131-314 (`mapGeoCheckToResults`)
- **Source:** Agent 2
- **Issue:** The `toCamelCase` function recursively converts ALL object keys in API responses, including keys inside `metricStatuses` (a `Record<string, string>` dictionary mapping metric names to "PASS"/"FAIL"). After conversion, PascalCase keys like `"IsoCenterSize"` become `"isoCenterSize"`, and snake_case keys like `"mlc_leaf_position"` become `"mlcLeafPosition"`. However, `mapGeoCheckToResults` looks up statuses using the original casing:
  ```typescript
  // Line 172: key is 'IsoCenterSize' (PascalCase)
  { name: 'Iso Center Size', value: gc.isoCenterSize, key: 'IsoCenterSize' }
  // Line 216: key is 'mlc_leaf_position' (snake_case)
  const mlcStatus = (metricStatuses['mlc_leaf_position'] || 'PASS')
  ```
  These lookups return `undefined` because the actual keys have been converted to camelCase. The `|| 'PASS'` fallback then makes every geometry metric display as PASS. This affects all geometry groups: IsoCenter, Collimation, Gantry, Couch, Jaws, Jaws Parallelism, MLC Offsets, MLC Leaves, and MLC Backlash. Additionally, the MLC Leaves A/B group status expression `(gc.mlcLeavesA && metricStatuses['mlc_leaf_position']) === 'FAIL'` (line 236) suffers from both the key mismatch AND a fragile `&&` operator precedence pattern.
- **Clinical/Production Impact:** A linear accelerator could have failing geometry checks (isocenter drift, MLC leaf errors, gantry offset, jaw misalignment) and the dashboard would display everything as PASS. Physicists relying on this dashboard would not be alerted to geometry issues that directly affect treatment accuracy.
- **Recommended Fix:** Two options:
  1. **Exclude dictionaries from toCamelCase** — Add a skip-list for known dictionary fields:
  ```typescript
  const DICTIONARY_FIELDS = new Set(['metricStatuses', 'metric_statuses', 'MetricStatuses']);
  const toCamelCase = (obj: any, skipConversion = false): any => {
    if (Array.isArray(obj)) return obj.map(v => toCamelCase(v));
    if (obj !== null && obj.constructor === Object) {
      return Object.keys(obj).reduce((result, key) => {
        const camelKey = skipConversion ? key : /* existing conversion */;
        const finalKey = skipConversion ? key : /* existing conversion */;
        const shouldSkipChildren = DICTIONARY_FIELDS.has(finalKey);
        return { ...result, [finalKey]: toCamelCase(obj[key], shouldSkipChildren) };
      }, {});
    }
    return obj;
  };
  ```
  2. **Normalize lookup keys to match toCamelCase output** — Simpler but requires updating every key reference in `resultTransformers.ts`:
  ```typescript
  // Convert PascalCase lookup key to camelCase:
  const cc = (key: string) => key.charAt(0).toLowerCase() + key.slice(1);
  // Then: metricStatuses[cc('IsoCenterSize')] || 'UNKNOWN'
  ```
- **Estimated Effort:** Small-Medium (option 2 is a few hours; option 1 is more robust but requires testing)

---

#### C3: Fail-Open Pattern — Missing Status Fields Default to PASS Instead of UNKNOWN
- **Category:** Clinical Correctness
- **Location:** `mpc-plus/lib/transformers/resultTransformers.ts`, lines 79, 94, 101, 111, 145
- **Source:** Agent 2
- **Issue:** Every status field uses a logical OR with `'pass'` or `'PASS'` as the fallback:
  ```typescript
  const status = (beam.relOutputStatus || 'pass').toLowerCase();     // line 79
  const status = (beam.relUniformityStatus || 'pass').toLowerCase(); // line 94
  const status = (beam.centerShiftStatus || 'pass').toLowerCase();   // line 101
  const overallStatus = (beam.status || 'PASS').toUpperCase();       // line 111
  const backendStatus = metricStatuses[def.key] || 'PASS';           // line 145
  ```
  This means: if the backend omits a status field (bug, schema change, network truncation), if `toCamelCase` renames a field causing a property mismatch, or if the value is `null`/empty — the UI shows PASS. In clinical quality assurance software, the safe default must be UNKNOWN or WARNING, not PASS. A fail-open design makes system errors invisible.
- **Clinical/Production Impact:** If the backend has a bug or data corruption that drops status fields, every check silently shows as PASS. A malfunctioning machine could continue treating patients because the dashboard shows green.
- **Recommended Fix:** Change all fallbacks to `'unknown'`:
  ```typescript
  const status = (beam.relOutputStatus || 'unknown').toLowerCase();
  const backendStatus = metricStatuses[def.key] || 'UNKNOWN';
  ```
  Add an "Unknown" status style to `MetricTable.tsx` and `CheckGroup.tsx` — render it with a gray badge and question-mark icon so it is visually distinct from both PASS and FAIL.
- **Estimated Effort:** Small (string replacements + one new CSS style)

---

#### C4: DOC Factor Division-by-Zero and Missing Range Validation
- **Category:** Clinical Correctness / Data Integrity
- **Location:** `mpc-plus/components/settings/DocFactorSettings.tsx`, lines 52-53; `mpc-plus/lib/api.ts`, line 641
- **Source:** Agent 2
- **Issue:** Three problems in the DOC factor workflow:
  1. **Division by zero:** The preview formula `parseFloat(msdAbs) / selectedBeamCheck.relOutput` has no guard against `relOutput === 0`. In the Supabase fallback path (`api.ts` line 641), a NULL `rel_output` is defaulted to `0` via `b.rel_output ?? 0`. If a user selects this beam check, the preview shows `Infinity` and the backend receives `mpcRel: 0`.
  2. **No range validation:** The `msdAbs` input field (`DocFactorSettings.tsx` lines 449-456) has no min/max constraints. A user entering `1000` instead of `1.0000` (fat-finger error) would produce a DOC factor 1000x too large. There is no warning for out-of-range values.
  3. **No unit documentation:** The form label says "Measured Absolute Output (Msd Abs)" with no unit specification. The step size of `0.0001` suggests a value near 1.0, but this is not explicit. A user unfamiliar with the convention could enter a value in the wrong units.
- **Clinical/Production Impact:** An incorrect DOC factor systematically scales all absolute output values for a beam type. If wildly wrong (Infinity, 0, or orders of magnitude off), absolute output readings become meaningless. A 5% output drift could appear normal, or a stable machine could appear dangerously drifted.
- **Recommended Fix:**
  ```typescript
  // 1. Division-by-zero guard:
  const calculatedDocFactor = selectedBeamCheck && msdAbs && selectedBeamCheck.relOutput !== 0
      ? parseFloat(msdAbs) / selectedBeamCheck.relOutput
      : null;

  // 2. Range validation warning:
  const isReasonable = calculatedDocFactor !== null
      && calculatedDocFactor > 0.5 && calculatedDocFactor < 2.0;
  // Show amber warning if outside range; still allow save with explicit confirmation

  // 3. Fix Supabase fallback:
  relOutput: b.rel_output ?? null, // NOT 0; filter out entries with null relOutput

  // 4. Add unit labels to the form:
  <Label>Measured Absolute Output (cGy/MU at reference conditions)</Label>
  <p className="text-xs text-gray-500 mt-1">
    Typical values: 0.95 to 1.05 cGy/MU. Enter the ion chamber reading
    at your institution's reference conditions.
  </p>
  ```
- **Estimated Effort:** Small-Medium

---

### IMPORTANT

#### I1: No Test Infrastructure — Zero Automated Tests for Clinical Data Paths
- **Category:** Quality Assurance / Safety Net
- **Location:** Entire repository — no `*.test.*` files, no test runner, no test dependencies in `package.json`
- **Source:** Agents 1, 4
- **Issue:** There are absolutely zero automated tests in this project. No unit tests, no integration tests, no component tests, no end-to-end tests. The `resultTransformers.ts` file — which contains pass/fail display logic, DOC factor arithmetic, and geometry status mapping — has no automated verification. The `toCamelCase` function has no tests to catch the key-destruction bug (C2). The threshold lookup logic in `ThresholdContext` is untested.
- **Clinical/Production Impact:** Without tests, there is no safety net for the most critical code paths. Any future change to the data transformation layer could introduce display bugs affecting clinical decisions, with no automated way to catch regressions.
- **Recommended Fix:** Add Vitest and write focused tests:
  ```json
  // package.json additions:
  "devDependencies": {
    "vitest": "^3.0.0",
    "@testing-library/react": "^16.0.0"
  },
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest"
  }
  ```
  Priority test targets: `mapBeamsToResults()` (null values, missing thresholds, DOC factor application), `mapGeoCheckToResults()` (metricStatuses lookup, group status aggregation), `formatMetricValue()` (edge cases: NaN, Infinity, empty string), `toCamelCase()` (nested dictionaries, arrays, PascalCase, snake_case).
- **Estimated Effort:** Medium (framework setup is quick; writing 20-30 meaningful tests takes a few days)

---

#### I2: No CI/CD Pipeline
- **Category:** Development Process / Quality Assurance
- **Location:** Entire repository — no `.github/workflows/`, no CI configuration
- **Source:** Agents 1, 4
- **Issue:** There is no continuous integration pipeline to run linting, type-checking, building, or tests on pull requests. Broken code can be merged without any automated quality gate. For a multi-contributor capstone project, this significantly increases the risk of regressions.
- **Clinical/Production Impact:** Without CI, a developer could inadvertently introduce a type error or lint violation that breaks the build. In a clinical application, undetected regressions could affect data display correctness.
- **Recommended Fix:** Add a GitHub Actions workflow (`.github/workflows/ci.yml`):
  ```yaml
  name: CI
  on: [push, pull_request]
  jobs:
    build:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v4
        - uses: actions/setup-node@v4
          with: { node-version: 20 }
        - run: npm ci
        - run: npm run lint
        - run: npx tsc --noEmit
        - run: npm run build
        - run: npm test  # once tests exist
  ```
- **Estimated Effort:** Small (10-15 minutes for a basic workflow)

---

#### I3: `toCamelCase` Applied Inconsistently Across API Functions
- **Category:** Data Integrity / Reliability
- **Location:** `mpc-plus/lib/api.ts` — multiple functions
- **Source:** Agents 1, 2
- **Issue:** `toCamelCase` is applied to REST responses in `fetchBeams` (line 181), `fetchGeoChecks` (line 291), `fetchThresholds` (line 326), `approveBeams` (line 210), and `saveThreshold` (line 351). However, it is NOT applied to `fetchMachines` (line 63), `fetchUpdates` (line 84), `fetchResults` (line 106), `fetchBeamTypes` (line 142), `fetchDocFactors` (line 475), or `fetchBeamChecksForDate` (line 621). If the backend returns PascalCase keys (as the OpenAPI spec's PascalCase property names suggest), these functions would return data with mismatched casing, causing undefined property access in the UI. Notably, `fetchDocFactors` skipping `toCamelCase` means `docFactor.docFactorValue` could be `undefined` (actual key would be `DocFactorValue`), silently disabling all absolute output calculations.
- **Clinical/Production Impact:** Missing key normalization could cause DOC factor values to be silently ignored (no absolute output shown) or machine data to render incompletely.
- **Recommended Fix:** Apply `toCamelCase` in `safeFetch()` itself so all REST responses are normalized consistently:
  ```typescript
  const safeFetch = async (input: RequestInfo, init?: RequestInit) => {
    // ... existing header logic ...
    const res = await fetch(input, { ...(init || {}), headers });
    if (!res.ok) { /* existing error handling */ }
    const json = await res.json().catch(() => null);
    return json ? toCamelCase(json) : null;
  };
  ```
  Then remove the individual `toCamelCase()` calls from each function.
- **Estimated Effort:** Small

---

#### I4: Missing Units on Metric Value Displays
- **Category:** Clinical UX / Data Interpretation
- **Location:** `mpc-plus/lib/transformers/resultTransformers.ts`, lines 9-21 (`formatMetricValue`); lines 75, 93, 100 (metric name creation)
- **Source:** Agents 2, 4
- **Issue:** The `formatMetricValue` function applies `%` suffix only when the metric name contains `"output change"` or `"uniformity change"` (lines 14-16). But actual metric names are `"Relative Output (6x)"` and `"Relative Uniformity (6x)"` — they do NOT contain "change". So the percentage code is dead code. All beam output and uniformity values display as bare numbers (e.g., `"1.002"` with no `%`). Center Shift displays without `mm`. The settings page defines units (`'Relative Output (%)'`, `'Center Shift (mm)'`) but these are not carried through to the results display.
- **Clinical/Production Impact:** Without visible units, a value like `1.002` could be misinterpreted as 1.002%, a ratio of 1.002, or 100.2% depending on context. Misinterpreting units could lead to incorrect clinical decisions, especially for users unfamiliar with MPC conventions.
- **Recommended Fix:**
  ```typescript
  // Update conditions to match actual metric names:
  if (lower.includes('output') || lower.includes('uniformity')) {
      return `${num.toFixed(2)}%`;
  }
  if (lower.includes('center shift')) {
      return `${num.toFixed(3)} mm`;
  }
  ```
- **Estimated Effort:** Small

---

#### I5: DOC Factor Form Lacks Unit Labels and Expected-Range Guidance
- **Category:** Clinical UX / Safety
- **Location:** `mpc-plus/components/settings/DocFactorSettings.tsx`, lines 446-457
- **Source:** Agent 2
- **Issue:** The DOC factor creation form asks for "Measured Absolute Output (Msd Abs)" with no unit specification, no calibration condition documentation, and no helper text. The MPC relative output is shown as `Rel: {check.relOutput.toFixed(4)}` with no units either. A user entering a value in cGy instead of cGy/MU (or Gy instead of cGy) would produce a DOC factor off by a multiplicative factor, and there is nothing in the UI to catch this.
- **Clinical/Production Impact:** Dose output is the single most critical parameter in radiation therapy. A wrong-unit entry would systematically corrupt all absolute output calculations for that beam type.
- **Recommended Fix:** Add explicit labels and helper text:
  ```typescript
  <Label>Measured Absolute Output (cGy/MU at reference conditions)</Label>
  <p className="text-xs text-gray-500 mt-1">
    Enter the ion chamber reading at your institution's reference conditions.
    Typical values: 0.95 to 1.05.
  </p>
  ```
  Consider making the expected unit and conditions institution-configurable.
- **Estimated Effort:** Small

---

#### I6: Approval Workflow Allows Approving FAIL Results Without Explicit Acknowledgment
- **Category:** Clinical Safety / Workflow
- **Location:** `mpc-plus/app/result-detail/page.tsx`, lines 290-323 (`handleApproveAll`)
- **Source:** Agents 3, 4
- **Issue:** The approval flow filters out already-approved items but does not distinguish PASS from FAIL results. A physicist can approve beams or geochecks with FAIL status using the same single click as PASS results, with no additional confirmation or justification required. The `alert()` calls for errors (lines 293, 319, 366) are also jarring browser-native dialogs inconsistent with the application's design.
- **Clinical/Production Impact:** During a busy shift, a physicist could quickly page through the approval modal and approve FAIL results without fully processing the failure. There is no record of why a failing result was accepted.
- **Recommended Fix:**
  1. If any reviewable item has FAIL status, show an explicit warning dialog: "The following checks have FAIL status: [list]. Are you sure you want to approve? Please provide a justification."
  2. Store the justification comment with the approval record.
  3. Replace `alert()` with inline toast notifications or Radix Dialog components.
- **Estimated Effort:** Medium

---

#### I7: Graph Data Silently Overwrites Multiple Same-Day Checks
- **Category:** Data Integrity / UX
- **Location:** `mpc-plus/lib/services/graphService.ts`, lines 104-121
- **Source:** Agent 2
- **Issue:** When aggregating beam data for graphs, multiple beam checks of the same type on the same day overwrite each other:
  ```typescript
  dayBeams.forEach(b => {
      if (b.type) {
          dataPoint[key] = b.relOutput;  // Overwrites previous same-day value
      }
  });
  ```
  If MPC is run twice in one day (common — e.g., morning check shows a problem, repeated after adjustment), only the last check appears on the graph. Earlier anomalous results are silently discarded.
- **Clinical/Production Impact:** A transient machine issue visible in the first check of the day would be hidden on the graph if a later check was normal. A physicist reviewing the trend graph would see a smooth line and miss the anomaly.
- **Recommended Fix:** At minimum, add a tooltip indicating how many checks occurred per day. Preferably, average values or show multiple data points when zoomed in.
- **Estimated Effort:** Medium

---

#### I8: No Security Headers Configured
- **Category:** Security / Deployment
- **Location:** `mpc-plus/next.config.ts`, lines 1-7 (empty configuration)
- **Source:** Agent 3
- **Issue:** The Next.js configuration is entirely empty. There are no Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, or Strict-Transport-Security headers. In a medical application deployed on hospital infrastructure, these omissions increase the attack surface.
- **Clinical/Production Impact:** Without CSP, an XSS vulnerability could exfiltrate clinical data or forge approvals. Without X-Frame-Options, the application could be clickjacked. Without HSTS, users could be subject to SSL stripping.
- **Recommended Fix:** Add security headers to `next.config.ts`:
  ```typescript
  const nextConfig: NextConfig = {
    async headers() {
      return [{
        source: '/(.*)',
        headers: [
          { key: 'X-Frame-Options', value: 'DENY' },
          { key: 'X-Content-Type-Options', value: 'nosniff' },
          { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
          { key: 'Strict-Transport-Security', value: 'max-age=31536000; includeSubDomains' },
        ],
      }];
    },
  };
  ```
- **Estimated Effort:** Small

---

#### I9: API Endpoint Mismatch — Frontend Calls `/accept` but OpenAPI Spec Defines `/approve`
- **Category:** Integration / Reliability
- **Location:** `mpc-plus/lib/api.ts`, lines 204, 241; `mpc-plus/api.yaml`, line 451
- **Source:** Agent 1
- **Issue:** `approveBeams` calls `${API_BASE}/beams/accept` and `approveGeoChecks` calls `${API_BASE}/geochecks/accept`, but the OpenAPI spec defines the endpoint as `/beams/approve`. The `/geochecks/accept` (or `/geochecks/approve`) endpoint does not appear in the spec at all. If the backend follows the spec, both approval calls will 404.
- **Clinical/Production Impact:** Approvals would silently fail when connected to a spec-compliant backend. The error would surface as an alert dialog but the root cause would not be obvious.
- **Recommended Fix:** Verify with the backend team which endpoint name is correct and align the frontend code, the OpenAPI spec, and the backend implementation. Add the geochecks approval endpoint to the spec.
- **Estimated Effort:** Small

---

#### I10: No Audit Trail for Approvals or Configuration Changes
- **Category:** Regulatory Compliance / Traceability
- **Location:** `mpc-plus/lib/api.ts`, lines 201-268 (approve functions); lines 342-384 (threshold save); lines 551-608 (DOC factor CRUD)
- **Source:** Agent 3
- **Issue:** There is no logging, audit trail, or revision history beyond the `approved_by` and `approved_date` fields on records themselves. Threshold modifications, DOC factor creation/deletion, and approval changes are fire-and-forget with no immutable record. If an approval is made in error or a threshold is changed to a dangerously permissive value, there is no way to trace who made the change or what the previous value was.
- **Clinical/Production Impact:** Without an audit trail, unauthorized threshold changes could go undetected. A threshold silently changed from 3% to 30% would cause failing results to appear as passing. This also creates regulatory compliance gaps (21 CFR Part 11 requires audit trails for electronic records).
- **Recommended Fix:** This is primarily a backend feature (append-only audit log table). The frontend should: (1) display audit history in the settings and approval views, (2) include a "reason for change" field when modifying thresholds or DOC factors, (3) show the last-modified-by and timestamp on all configurable items.
- **Estimated Effort:** Large (backend + frontend; can be phased)

---

### MODERATE

#### M1: Monolithic 674-Line `api.ts` with Duplicate Type Definitions
- **Category:** Code Quality / Maintainability
- **Location:** `mpc-plus/lib/api.ts`, lines 1-674; `mpc-plus/models/Threshold.ts`
- **Source:** Agents 1, 4
- **Issue:** All API functions for beams, geochecks, machines, updates, thresholds, DOC factors, reports, and authentication are in a single file. It also defines inline TypeScript interfaces (`Threshold` at line 312, `DocFactor` at line 437, `BeamCheckOption` at line 454, etc.) that duplicate or conflict with models in `/models/`. For example, the `Threshold` interface in `api.ts` has `value: number` (required) while `models/Threshold.ts` has `value?: number` (optional). The model version is dead code — the API version is used everywhere.
- **Recommended Fix:** Split into `lib/api/beams.ts`, `lib/api/geochecks.ts`, `lib/api/thresholds.ts`, `lib/api/docfactors.ts`, `lib/api/machines.ts`, `lib/api/auth.ts`, with a barrel `lib/api/index.ts`. Move inline interfaces to `models/` and consolidate the duplicate `Threshold` type.
- **Estimated Effort:** Medium

---

#### M2: `any[]` Return Types in Graph Service Defeat Type Safety
- **Category:** Code Quality / Type Safety
- **Location:** `mpc-plus/lib/services/graphService.ts`, lines 70-75; `mpc-plus/hooks/useGraphData.ts`, lines 7-8
- **Source:** Agents 1, 4
- **Issue:** `fetchGraphData` returns `beams: any[]` and `geoChecks: any[]` with an explicit comment: "Using any[] temporarily." The `useGraphData` hook mirrors this with `useState<any[]>([])`. This defeats TypeScript's purpose in a project where data type correctness is safety-critical. The comment acknowledges there is no circular dependency preventing proper types.
- **Recommended Fix:** Import `CheckGroup` and `GeoCheck` from models and use them as return types. Update the hook's state types accordingly.
- **Estimated Effort:** Small

---

#### M3: Calendar Color Ambiguity — Warning and Pending Approval Use Same Yellow
- **Category:** UX / Clinical Interpretation
- **Location:** `mpc-plus/app/results/page.tsx`, lines 598-620
- **Source:** Agent 4
- **Issue:** In the calendar view, a PASS result that is not yet approved displays with the same yellow background as a WARNING result. The legend confirms "Pending Sign Off / Warning" share the same color. A physicist scanning the calendar could mistake an unapproved-but-passing day for a warning, or ignore a genuine warning thinking it is just pending approval.
- **Recommended Fix:** Use a distinct color for "pass but unapproved" (e.g., blue or gray) or add icon overlays (clock for pending, exclamation for warning).
- **Estimated Effort:** Small

---

#### M4: Accessibility Gaps — Missing ARIA Labels, Keyboard Navigation, Color-Only Status Indicators
- **Category:** Accessibility / UX
- **Location:** `mpc-plus/app/results/page.tsx`, lines 562-629; `mpc-plus/components/results/MetricTable.tsx`, lines 39-41
- **Source:** Agent 4
- **Issue:** The calendar grid uses plain `<div>` elements without `role`, `aria-label`, `tabIndex`, or keyboard handlers. Month navigation arrows lack `aria-label`. Pass/fail status in MetricTable uses small 8px colored dots with no shape differentiation or text alternative, which may be insufficient for users with color vision deficiency.
- **Recommended Fix:** Add `role="grid"` to the calendar container, `role="gridcell"` to day cells, `aria-label` with date and status information, `tabIndex={0}` and `onKeyDown` handlers. Add shape differentiation to status dots (checkmark for pass, X for fail, question mark for unknown).
- **Estimated Effort:** Medium

---

#### M5: Report Generation Logic Duplicated Across Two Pages
- **Category:** Code Quality / Maintainability
- **Location:** `mpc-plus/app/results/page.tsx`, lines 147-186; `mpc-plus/app/result-detail/page.tsx`, lines 331-368
- **Source:** Agent 4
- **Issue:** The report generation workflow (state management, date range handling, check selection, `formatDate` helper, and save/download handler) is implemented independently in both the results page and the result-detail page. Bug fixes or feature changes must be applied in two places.
- **Recommended Fix:** Extract a `useReportGeneration(machineId)` custom hook encapsulating all report state and handlers.
- **Estimated Effort:** Small-Medium

---

#### M6: Dual Data Source Architecture (REST + Supabase) Creates Maintenance Burden
- **Category:** Architecture / Maintainability
- **Location:** `mpc-plus/lib/api.ts`, every API function
- **Source:** Agent 1
- **Issue:** Every API function contains a three-branch pattern: `if (API_BASE) { ... } if (supabase) { ... } return []`. The Supabase fallback diverges in several places: `fetchBeams` via Supabase does not support grouping (line 191-192), `fetchBeamVariantsWithIds` only works with Supabase (line 656-673), and `toCamelCase` is applied inconsistently between paths. This doubles the bug surface area.
- **Recommended Fix:** Decide on one primary data access path before delivery. If the REST API is the production path, mark Supabase paths as development-only with clear console warnings. If Supabase is production, generate a proper typed client from the schema.
- **Estimated Effort:** Medium (decision + cleanup)

---

#### M7: Large Monolithic Page Components
- **Category:** Code Quality / Maintainability
- **Location:** `mpc-plus/app/results/page.tsx` (~715 lines); `mpc-plus/app/settings/page.tsx` (~883 lines); `mpc-plus/app/result-detail/page.tsx` (~583 lines)
- **Source:** Agent 4
- **Issue:** These page components manage many concerns simultaneously (data fetching, state management, caching, UI rendering, modal management). The settings page is particularly dense, handling theme, thresholds, graph settings, baseline settings, and DOC factors in a single file (though DOC factors were properly extracted).
- **Recommended Fix:** Extract a `useResultsCalendar` hook for month navigation/caching/prefetching. Extract threshold settings into a `ThresholdSettings` component (matching the pattern of `DocFactorSettings`). This is a "best practice over time" item.
- **Estimated Effort:** Medium

---

#### M8: `dangerouslySetInnerHTML` Pattern in Root Layout
- **Category:** Security / Code Quality
- **Location:** `mpc-plus/app/layout.tsx`, lines 37-66
- **Source:** Agent 3
- **Issue:** The root layout uses `dangerouslySetInnerHTML` to inject an inline script that reads from `localStorage`, parses it as JSON, and applies CSS properties. While the current code is not directly exploitable (the script is a string literal, and `style.setProperty` does not execute scripts), the pattern of using `dangerouslySetInnerHTML` in a medical application warrants caution. Future modifications to this inline script could introduce a stored XSS vector if combined with a same-origin write to localStorage.
- **Recommended Fix:** Replace with a React `useEffect` in a client component, or use Next.js `beforeInteractive` script strategy. Validate parsed localStorage data with a schema (e.g., Zod).
- **Estimated Effort:** Small

---

### MINOR

#### N1: ~50 `console.log`/`warn`/`error` Statements in Production Code
- **Category:** Code Quality / Information Leakage
- **Location:** `mpc-plus/app/settings/page.tsx` (12 occurrences); `mpc-plus/components/settings/DocFactorSettings.tsx` (3); `mpc-plus/lib/api.ts` (10+); various other files
- **Source:** Agents 3, 4
- **Issue:** Verbose debug logging (`console.log('[updateThresholdValue] Called with:', { metric, value, ... })`) is left throughout the codebase, particularly in the settings page. These leak internal data structures to anyone who opens browser dev tools.
- **Recommended Fix:** Remove debug `console.log` statements. For error logging that should remain, gate behind `process.env.NODE_ENV === 'development'` or use a structured logging utility.
- **Estimated Effort:** Small

---

#### N2: Duplicate `searchParams.set` Calls in `fetchBeams` and `fetchGeoChecks`
- **Category:** Code Quality
- **Location:** `mpc-plus/lib/api.ts`, lines 176-179 and 286-289
- **Source:** Agents 1, 2, 4
- **Issue:** `startDate` and `endDate` query parameters are set twice each in both functions. The second `.set()` overwrites the first with the same value. Functionally harmless but indicates a copy-paste error.
- **Recommended Fix:** Remove the duplicate lines (178-179 and 288-289).
- **Estimated Effort:** Trivial

---

#### N3: Dead Code — `API_CONSTANTS`, Unused Imports, Non-Functional Buttons
- **Category:** Code Quality
- **Location:** `mpc-plus/constants/ui.ts`, lines 84-96; `mpc-plus/hooks/useResultDetailData.ts`, lines 1-5; `mpc-plus/app/page.tsx`, lines 142-144, 165
- **Source:** Agents 1, 4
- **Issue:** `API_CONSTANTS` contains mock delays and probabilities no longer referenced. `useResultDetailData` imports `useEffect`, `useCallback`, and API functions that are unused. The "View All Updates" button and UpdateCard `onClick` handlers are no-ops.
- **Recommended Fix:** Remove dead code. Wire or disable non-functional buttons.
- **Estimated Effort:** Small

---

#### N4: Dynamic Tailwind Class Will Not Be Generated
- **Category:** UI Bug
- **Location:** `mpc-plus/app/results/page.tsx`, line 584
- **Source:** Agent 4
- **Issue:** `` `min-h-[${CALENDAR_CONSTANTS.MIN_CALENDAR_HEIGHT}px]` `` constructs a Tailwind class dynamically at runtime. Tailwind purges unused classes based on static analysis and will not generate this CSS rule.
- **Recommended Fix:** Use a static class (`min-h-[80px]`) or inline style (`style={{ minHeight: '80px' }}`).
- **Estimated Effort:** Trivial

---

#### N5: Inconsistent Dark Mode Support — Dead `dark:` Classes
- **Category:** Code Quality
- **Location:** `mpc-plus/app/settings/page.tsx`; `mpc-plus/components/settings/DocFactorSettings.tsx`; `mpc-plus/lib/settings.ts`, line 218
- **Source:** Agent 4
- **Issue:** The settings page and DocFactorSettings include extensive `dark:` Tailwind variants, but `applyTheme()` always removes the `dark` class (line 218: `root.classList.remove('dark')`). The settings text confirms "The application is locked to Light mode." Meanwhile, other pages do not include `dark:` variants. These are dead CSS classes.
- **Recommended Fix:** Remove `dark:` variants from files where they exist, or document dark mode as a planned future feature.
- **Estimated Effort:** Small

---

#### N6: Duplicate Type Definitions and Utility Functions
- **Category:** Code Quality
- **Location:** `mpc-plus/models/Threshold.ts` vs `mpc-plus/lib/api.ts` line 312; `formatDate` in 4 locations
- **Source:** Agents 1, 4
- **Issue:** The `Threshold` interface exists in both `models/Threshold.ts` (with `value?: number` optional) and `api.ts` (with `value: number` required). The model version is dead code. `formatDate` is reimplemented in at least 4 files with slightly different formats. The hardcoded fallback beam types list (`['6x', '6xFFF', '10x', ...]`) is duplicated in `results/page.tsx`.
- **Recommended Fix:** Consolidate `Threshold` into `models/Threshold.ts`. Create a shared `lib/formatters.ts` for date formatting. Extract fallback beam types to a constant.
- **Estimated Effort:** Small

---

#### N7: `resultsCache` Grows Unbounded
- **Category:** Performance
- **Location:** `mpc-plus/app/results/page.tsx`, lines 61, 248-252, 296-300
- **Source:** Agent 4
- **Issue:** The results cache state object grows with every month fetched (including 6 prefetched neighbors per navigation) with no eviction. Over long sessions with multiple machines, this could consume significant memory and trigger re-renders on every cache write.
- **Recommended Fix:** Add LRU eviction (keep last 12-15 entries) or move the cache to a `useRef` to avoid re-render triggers.
- **Estimated Effort:** Small

---

#### N8: `try/catch` Blocks That Just Rethrow
- **Category:** Code Quality
- **Location:** `mpc-plus/lib/api.ts`, lines 75-77, 94-96, 152-154, 196-198, 306-308
- **Source:** Agent 1
- **Issue:** Several API functions wrap their body in `try { ... } catch (err) { throw err; }` with no logging or transformation. This is a no-op that adds nesting.
- **Recommended Fix:** Either remove the try/catch or add consistent `console.error` logging.
- **Estimated Effort:** Trivial

---

#### N9: `safeFetch` Silently Returns `null` on Non-JSON Responses
- **Category:** Reliability
- **Location:** `mpc-plus/lib/api.ts`, line 55
- **Source:** Agent 1
- **Issue:** `return res.json().catch(() => null)` means an HTML error page or malformed JSON on a 200 OK response silently returns `null`. Callers expecting arrays would crash.
- **Recommended Fix:** Log a warning when JSON parsing fails on a 200 response. Distinguish 204 No Content (expected empty) from parse failures.
- **Estimated Effort:** Small

---

#### N10: Miscellaneous — Missing Mobile Nav, `.gitignore` Bloat, `tsconfig` Duplicates, Placeholder URLs
- **Category:** Various
- **Location:** `mpc-plus/components/ui/Navbar.tsx` line 23; `mpc-plus/.gitignore` lines 43-157; `mpc-plus/tsconfig.json` lines 38-39; `mpc-plus/api.yaml` lines 6-13
- **Source:** Agents 1, 4
- **Issue:** Navigation links are hidden on mobile (`hidden md:flex`) with no hamburger menu alternative. The `.gitignore` contains 100+ irrelevant C#/Python/.NET patterns. `tsconfig.json` has duplicate backslash-style entries. The OpenAPI spec has `example.com` placeholder URLs.
- **Recommended Fix:** Add a mobile hamburger menu. Trim `.gitignore` to Node.js patterns. Remove `tsconfig` duplicates. Update API spec URLs.
- **Estimated Effort:** Small (each individually trivial)

---

### Positive Callouts

#### P1: Clean Layered Architecture with Proper Separation of Concerns
- **Category:** Architecture
- **Location:** Project-wide directory structure: `models/`, `lib/transformers/`, `lib/services/`, `hooks/`, `components/` (with `ui/`, `dashboard/`, `results/`, `settings/` subdirectories), `constants/`
- **Source:** Agents 1, 4
- **Detail:** The team has built a navigable, maintainable codebase where each layer has a clear responsibility. Models define data shapes, transformers handle data mapping, services manage business logic, hooks encapsulate React state, and components handle rendering. This is professional-grade project structure that makes the codebase testable in isolation and approachable for new contributors.

---

#### P2: ThresholdContext Provides Clean Global State Management
- **Category:** Architecture / React Patterns
- **Location:** `mpc-plus/lib/context/ThresholdContext.tsx`
- **Source:** Agents 1, 4
- **Detail:** Using React Context to fetch thresholds once at the root layout and provide a `getThreshold()` lookup API avoids prop-drilling and redundant API calls. The `refreshThresholds()` function allows the settings page to force a refresh after saves. The hook properly validates it is called within the provider. This is a well-designed, idiomatic React pattern.

---

#### P3: Intelligent Calendar Prefetching with Deduplication
- **Category:** UX Engineering
- **Location:** `mpc-plus/app/results/page.tsx`, lines 267-306
- **Source:** Agents 1, 4
- **Detail:** The results page prefetches +/- 3 neighboring months in the background when a month is selected, uses a `fetchingRef` to prevent duplicate concurrent requests, and stores results in a client-side cache. This makes month navigation feel instant. The pattern of "show cached data immediately, then refresh in background" is well-implemented.

---

#### P4: DOC Factor Formula Mathematically Correct with Backend as Source of Truth
- **Category:** Clinical Correctness
- **Location:** `mpc-plus/components/settings/DocFactorSettings.tsx`, lines 52-53; `mpc-plus/lib/transformers/resultTransformers.ts`, lines 85-87; `mpc-plus/lib/api.ts`, line 551
- **Source:** Agent 2
- **Detail:** The DOC factor formula (`msdAbs / mpcRel`) correctly implements single-point cross-calibration scaling. The frontend computes the factor only for preview; the stored value is computed server-side (the `docFactorValue` field is omitted from the create payload). The absolute output application (`relOutput * docFactor.docFactorValue`) is also mathematically correct. This frontend-preview / backend-compute pattern is the right architecture for safety-critical calculations.

---

#### P5: Approval Modal Requires Viewing All Items Before Enabling Approve
- **Category:** Clinical Safety / UX
- **Location:** `mpc-plus/app/result-detail/page.tsx`, line 563
- **Source:** Agent 4
- **Detail:** The approval modal tracks which items the user has visited via `approvalVisitedIndices` and disables the "Approve All" button until every item has been viewed. The button also changes visual style (secondary vs. default variant) to indicate it is not yet ready. This prevents drive-by approvals and shows thoughtful clinical safety awareness.

---

#### P6: DocFactorSettings Component Demonstrates Excellent Encapsulation
- **Category:** Component Design
- **Location:** `mpc-plus/components/settings/DocFactorSettings.tsx`
- **Source:** Agent 4
- **Detail:** This 512-line self-contained component manages its own data fetching, state, UI, and CRUD operations. The progressive disclosure pattern (each step appears only after the previous is completed) is excellent UX for a complex clinical workflow. It is a model for how the threshold settings section should be structured.

---

#### P7: TypeScript Models Faithfully Mirror the OpenAPI Specification
- **Category:** Type Safety / Integration
- **Location:** `mpc-plus/models/` directory (all files)
- **Source:** Agent 1
- **Detail:** The TypeScript interfaces closely match the OpenAPI component schemas in field names, types, and optionality. The `GeoCheck` model comprehensively covers 30+ measurement fields including all MLC leaf data, couch positions, and jaw parallelism. Barrel exports via `models/index.ts` provide clean import paths. Consider auto-generating these from the spec using `openapi-typescript` to prevent drift.

---

## Cross-Cutting Concerns

1. **The `toCamelCase` bug (C2) combined with the fail-open defaults (C3) and the absence of tests (I1) creates a triple failure.** The key conversion silently destroys geometry status data, the fallback masks the destruction by showing PASS, and there are no tests to catch either issue. This is the highest-risk compound issue in the codebase: all geometry checks display as passing regardless of actual backend status, and there is no automated safety net.

2. **The mock authentication (C1) combined with client-supplied approval identity and no audit trail (I10) renders the entire approval workflow clinically meaningless.** There is no way to determine who actually approved a check, no way to prevent unauthorized approvals, and no history of what was changed. This affects regulatory compliance (21 CFR Part 11) and institutional liability.

3. **The inconsistent `toCamelCase` application (I3) across API functions means some data paths silently fail depending on the backend's key casing.** For example, if DOC factors are not properly deserialized due to missing key conversion, absolute output values silently disappear (no error, just a blank column). The dual data source architecture (M6) amplifies this because the Supabase and REST paths have different key conventions and different conversion behavior.

4. **Missing units on metric displays (I4) combined with missing units on the DOC factor form (I5) creates a systemic problem where no numerical value in the application carries explicit units.** For a radiation therapy application where values represent dose, position (mm), or percentage change, this is a significant gap that increases the risk of misinterpretation.

5. **The graph same-day overwrite (I7) combined with the calendar color ambiguity (M3) means that both the summary view and the trend view can hide or misrepresent machine issues.** The calendar conflates warnings with pending approvals, and the graph silently discards all but the last check of the day.

## Open-Source Readiness Checklist
- [ ] LICENSE file present and appropriate
- [ ] README with setup instructions, prerequisites, screenshots
- [ ] CONTRIBUTING.md with coding standards and PR process
- [ ] No secrets or institution-specific paths in committed code (verified: `.env` files properly excluded; note that `path` field in Beam/GeoCheck models may expose filesystem paths at runtime)
- [ ] Environment variable documentation (.env.example)
- [ ] API documentation (OpenAPI spec exists at `api.yaml` but has placeholder URLs)
- [ ] Architecture overview diagram or description
- [ ] Known limitations documented (especially: mock auth, Supabase-only features like `fetchBeamVariantsWithIds`, per-leaf MLC status not available from backend)
