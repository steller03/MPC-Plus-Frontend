# MPC Plus Frontend - Comprehensive Code Review

**Reviewer:** Claude (Automated Code Review)
**Date:** 2026-02-07
**Codebase:** MPC-Plus-Frontend (Next.js 16 / React 19 / TypeScript)
**Scope:** Full frontend application - architecture, clinical correctness, security, reliability, and code quality

---

## 1. Executive Summary

### What was done well

The MPC Plus frontend is a well-structured Next.js application that demonstrates solid software engineering fundamentals for a senior design capstone project. The team has built a comprehensive dashboard for monitoring Varian TrueBeam linac MPC data with features including calendar-based result browsing, interactive graphing with baseline comparison, threshold management, DOC (Dose Output Correction) factor management, and a physicist approval workflow. The UI is polished and leverages modern tooling (shadcn/ui, Recharts, Tailwind CSS v4) effectively.

### Top 5 priorities for the remaining month

1. **CRITICAL: Implement real authentication and authorization.** The `fetchUser()` function returns a hardcoded mock user. Any user can approve results, and there is no role-based access control. This is a safety blocker for clinical use.

2. **CRITICAL: Validate and document the DOC factor calculation.** The absolute dose conversion (`relOutput * docFactorValue`) needs formal verification against your clinic's protocol, with units documented and edge cases (division by zero, negative values) guarded.

3. **IMPORTANT: Add a test suite.** There are zero tests in the project. At minimum, write unit tests for `resultTransformers.ts` (the physics/data transformation layer) and the DOC factor calculation logic before any clinical deployment.

4. **IMPORTANT: Fix the approval workflow to be cryptographically attributable.** Currently approvals use a display name string (`user.name`) with no authentication backing it. A physicist's sign-off must be tied to a verified identity.

5. **IMPORTANT: Remove debug `console.log` statements and leftover development artifacts.** The settings page has extensive `console.log` calls with structured data that would leak internal state in production.

---

## 2. Critical Issues (Must fix before any clinical use)

### C1. No Authentication - Mock User Hardcoded

**File:** `lib/api.ts:128-135`

```typescript
export const fetchUser = async () => {
  // Pending real auth integration, return a mocked admin user for the UI
  return {
    id: 'mock-user-stephen',
    name: 'Stephen',
    role: 'Admin',
  };
};
```

**Impact:** Every user of the application is automatically "Stephen" with "Admin" role. There is no login flow, no session management, and no token validation. The OpenAPI spec defines a `/login` endpoint with JWT bearer auth, but it is not implemented in the frontend.

**Why this is critical for clinical use:** Regulatory frameworks (21 CFR Part 11 for FDA-regulated environments, or equivalent) require that electronic signatures be attributable to a specific individual. A physicist's approval of MPC results must be traceable to a verified identity.

**Recommendation:** Integrate with Supabase Auth (you already have the SDK) or your backend's `/login` endpoint. At minimum:
- Implement a login page that collects credentials
- Store and refresh JWT tokens
- Include the token in API requests via `Authorization: Bearer <token>`
- Gate the approval button behind verified authentication
- Display the actual authenticated user's name, not a hardcoded string

### C2. Approval Workflow Has No Authorization Enforcement

**File:** `app/result-detail/page.tsx:290-323`

The approval flow sends `user.name || user.id` as the `approvedBy` string. Because `fetchUser()` is mocked, this always sends "Stephen". But even with real auth, the current design has issues:

1. **No role check:** There is no verification that the user has physicist/admin privileges before allowing approval. Any authenticated user could approve results.
2. **No server-side validation:** The frontend sends a name string. The backend should verify the token and set `approvedBy` from the authenticated session, not trust the client-supplied value.
3. **No audit trail beyond the name:** There's no timestamp recorded client-side for when the review actually occurred (the server sets `approved_date`, but there's no record of review duration or which specific values were examined).

**Recommendation:**
- Add role-based UI guards: only show the "Approve Results" button if `user.role === 'Physicist'` or equivalent
- The backend should extract the approver identity from the JWT token, not from the request body
- Consider recording which check group index was active at approval time as evidence of review

### C3. DOC Factor Calculation - Division by Zero and Validation Gaps

**File:** `components/settings/DocFactorSettings.tsx:52-53`

```typescript
const calculatedDocFactor = selectedBeamCheck && msdAbs
    ? parseFloat(msdAbs) / selectedBeamCheck.relOutput
    : null;
```

**Issues:**
1. **Division by zero:** If `selectedBeamCheck.relOutput` is 0, this produces `Infinity`. There is no guard.
2. **No range validation on `msdAbs`:** The input accepts any number, including negatives. A measured absolute output should always be positive and within a physically plausible range (e.g., 0.5-2.0 Gy for typical clinical outputs, depending on calibration conditions).
3. **No validation that `docFactorValue` is within a reasonable range:** A DOC factor wildly different from ~1.0 (e.g., 0.001 or 1000) would indicate a data entry error and should trigger a warning.

**File:** `lib/transformers/resultTransformers.ts:85-88`

```typescript
if (docFactor && docFactor.docFactorValue) {
    const absOutput = beam.relOutput * docFactor.docFactorValue;
    absoluteValue = absOutput.toFixed(4);
}
```

**Issue:** The `docFactor.docFactorValue` check is falsy-based. A DOC factor value of exactly `0` would be silently skipped (which is actually protective), but a value of `0.0001` (clearly erroneous) would be applied without question.

**Recommendation:**
```typescript
// Guard against division by zero and invalid values
if (selectedBeamCheck.relOutput === 0) {
    setError('Cannot calculate DOC factor: relative output is zero');
    return;
}
const factor = parseFloat(msdAbs) / selectedBeamCheck.relOutput;
if (factor < 0.5 || factor > 2.0) {
    setError(`Calculated DOC factor (${factor.toFixed(4)}) is outside expected range [0.5, 2.0]. Please verify inputs.`);
    // Still allow saving but with a warning
}
```

### C4. Absolute Dose Units Are Not Documented or Displayed

**File:** `lib/transformers/resultTransformers.ts:84-88`, `components/results/MetricTable.tsx:61`

The absolute dose value is calculated and displayed, but:
1. **No units are shown.** The MetricTable displays it as a bare number. Is this cGy? Gy? MU? A physicist reviewing this needs to know.
2. **The formula is not documented anywhere in the UI or codebase.** The DOC factor settings modal shows the formula briefly (`msdAbs / mpcRel = docFactor`), but the inverse application (`relOutput * docFactor = absOutput`) is not shown to the user viewing results.
3. **No reference to calibration conditions.** The DOC factor is meaningless without knowing what setup conditions (SSD, field size, depth) the `msdAbs` measurement was taken under.

**Recommendation:** Add a column header like "Abs Output (cGy)" or whatever the correct unit is. Add a tooltip or info icon explaining the calculation. Document the expected calibration setup in the DOC factor creation dialog.

---

## 3. Important Issues (Should fix, ordered by impact)

### I1. Zero Test Coverage

There are no test files anywhere in the project. No Jest, Vitest, or Testing Library configuration exists.

**What to test first (highest value per effort):**
1. `resultTransformers.ts` - `mapBeamsToResults()` and `mapGeoCheckToResults()` are the core data transformation functions. Test with known inputs and verify correct metric extraction, threshold matching, DOC factor application, and status propagation.
2. `graphService.ts` - `fetchGraphData()` data aggregation logic.
3. DOC factor calculation - edge cases (zero relOutput, negative values, null fields).

**Recommendation:** Add Vitest (it integrates well with Next.js):
```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom
```

### I2. Inconsistent API Parameter Naming

The API client uses inconsistent parameter naming conventions between endpoints:

| Endpoint | Parameter Style |
|----------|----------------|
| `/beams` | `machineId`, `startDate`, `endDate` (camelCase) |
| `/geochecks` | `machine-id`, `start-date`, `end-date` (kebab-case) |
| `/results` | `machineId` (camelCase) |

**File:** `lib/api.ts:171-178` vs `lib/api.ts:282-289`

Additionally, there are **duplicate parameter assignments** in both `fetchBeams` and `fetchGeoChecks`:

```typescript
// lib/api.ts:176-179 - startDate and endDate are set TWICE
if (params.startDate) url.searchParams.set('startDate', params.startDate);
if (params.endDate) url.searchParams.set('endDate', params.endDate);
if (params.startDate) url.searchParams.set('startDate', params.startDate); // duplicate
if (params.endDate) url.searchParams.set('endDate', params.endDate);       // duplicate
```

**Recommendation:** Remove the duplicate lines. Standardize parameter naming (prefer camelCase or kebab-case consistently across all endpoints; coordinate with the backend team).

### I3. `console.log` Debug Statements Left in Production Code

**File:** `app/settings/page.tsx:311-313`

```typescript
console.log('[updateThresholdValue] Called with:', { metric, value, selectedMachineId, checkType, beamVariant });
console.log('[updateThresholdValue] Current thresholds sample:', prev.slice(0, 3).map(...));
```

There are ~15 `console.log` and `console.error` statements throughout `settings/page.tsx` and several in `DocFactorSettings.tsx` (lines 121, 134, 137) that output structured debugging data. These will appear in the browser console in production.

**Recommendation:** Remove all debug `console.log` statements. Keep `console.error` for genuine error conditions, but consider replacing them with a structured logging solution or at minimum wrapping them in a `NODE_ENV` check.

### I4. Large Page Components - `results/page.tsx` (715 lines), `result-detail/page.tsx` (583 lines), `settings/page.tsx` (883 lines)

These page components manage excessive amounts of state and logic. For example, `results/page.tsx` handles:
- Machine selection
- Month/year navigation
- Results caching with prefetching
- Calendar rendering
- Report generation modal state and logic

**Recommendation:** Extract custom hooks for the reusable patterns:
- `useMonthlyResults(machineId, month, year)` - encapsulates caching, prefetching, and fetching
- `useReportGeneration(machineId)` - encapsulates report modal state and submission
- The calendar grid rendering could be a `<CalendarGrid>` component

### I5. Hardcoded Beam Variant List as Fallback

**File:** `app/results/page.tsx:106-107`

```typescript
const defaults = ['6x', '6xFFF', '10x', '10xFFF', '15x', '6e', '9e', '12e', '16e', '20e'];
```

This hardcoded list appears twice (lines 106 and 112) as a fallback when `fetchBeamTypes()` fails. If the clinic's linac has different energies, this will be incorrect.

**File:** `lib/settings.ts:53-74` - The `BeamThresholds` type is also hardcoded to only four beam types: `beam-2.5x`, `beam-6x`, `beam-6xfff`, `beam-10x`.

**Recommendation:** The fallback is fine as a safety net, but it should log a warning that default values are being used. The `BeamThresholds` type in settings.ts should be made dynamic (use `Record<string, ThresholdValues>` instead of fixed keys) to support arbitrary beam types from the database.

### I6. MLC Leaf Status Tracking Is Coarse-Grained

**File:** `lib/transformers/resultTransformers.ts:200-238`

The extensive comments in this section (lines 200-230) explain that the backend uses a single generic key `mlc_leaf_position` for all MLC leaves. When any leaf fails, the status key is set to `FAIL`, but there's no way to identify *which* leaf failed. The same issue exists for backlash leaves (`mlc_backlash`).

**Impact:** A physicist reviewing MLC data needs to know which specific leaf is out of tolerance, not just that "something failed somewhere." This is important for clinical decision-making (e.g., is it a single leaf that can be scheduled for repair, or a systematic problem?).

**Recommendation:** This requires a backend change to store per-leaf status keys (e.g., `mlc_leaf_position_A_11`, `mlc_leaf_position_A_12`, etc.). On the frontend side, the code is already structured to handle per-leaf display once the data is available. Flag this as a backend enhancement request.

### I7. No Optimistic UI Updates or Loading States for Approvals

**File:** `app/result-detail/page.tsx:290-323`

When a physicist clicks "Approve All":
1. The button shows "Approving..." (good)
2. On success, `refresh()` is called which re-fetches all data
3. On failure, `alert()` is used (should be a proper toast/notification)

**Issues:**
- No optimistic update - the UI doesn't immediately reflect the approval; the user must wait for a full data refresh
- `alert()` blocks the UI thread and provides a poor UX for error handling
- If the network call succeeds but the refresh fails, the approval happened but the UI doesn't show it

**Recommendation:** Consider optimistic updates for the approval status, and replace `alert()` with a toast notification component.

### I8. `toCamelCase` Utility Has Subtle Bugs

**File:** `lib/api.ts:14-34`

```typescript
const toCamelCase = (obj: any): any => {
  if (Array.isArray(obj)) {
    return obj.map(v => toCamelCase(v));
  } else if (obj !== null && obj.constructor === Object) {
    // ...
  }
  return obj;
};
```

**Issues:**
1. `obj.constructor === Object` will fail for objects created with `Object.create(null)` (no constructor). Use `typeof obj === 'object'` with a null check instead.
2. The PascalCase-to-camelCase conversion (line 23: `finalKey = camelKey.charAt(0).toLowerCase() + camelKey.slice(1)`) applies to ALL keys, which means keys that should remain unchanged (e.g., single-character keys or already-camelCase keys) will be modified. For example, a key like `ID` would become `iD` instead of `id`.

**Recommendation:**
```typescript
const toCamelCase = (obj: unknown): unknown => {
  if (Array.isArray(obj)) return obj.map(toCamelCase);
  if (obj !== null && typeof obj === 'object' && !Array.isArray(obj)) {
    return Object.entries(obj as Record<string, unknown>).reduce(
      (result, [key, value]) => {
        const camelKey = key
          .replace(/_([a-z0-9])/g, (_, letter) => letter.toUpperCase())
          .replace(/^[A-Z]/, (c) => c.toLowerCase());
        return { ...result, [camelKey]: toCamelCase(value) };
      },
      {} as Record<string, unknown>
    );
  }
  return obj;
};
```

### I9. `API_BASE` URL Stripping Repeated Everywhere

**File:** `lib/api.ts` - The pattern `API_BASE.replace(/\/$/, '')` appears 20+ times throughout the file.

**Recommendation:** Strip the trailing slash once at definition time:
```typescript
const API_BASE = (process.env.NEXT_PUBLIC_API_URL || '').replace(/\/$/, '');
```

### I10. Supabase Client Has Unsafe `any` Type

**File:** `lib/supabaseClient.ts:9`

```typescript
let supabase = null as any;
```

This defeats TypeScript's type checking for all Supabase queries throughout the application.

**Recommendation:**
```typescript
import { createClient, SupabaseClient } from '@supabase/supabase-js';

let supabase: SupabaseClient | null = null;

if (supabaseUrl && supabasePublishableKey) {
  supabase = createClient(supabaseUrl, supabasePublishableKey);
}

export default supabase;
```

---

## 4. Minor Issues and Suggestions

### M1. `API_CONSTANTS` Contains Leftover Mock Delay/Probability Values

**File:** `constants/ui.ts:84-96`

```typescript
export const API_CONSTANTS = {
  DELAYS: { MACHINES: 1000, UPDATES: 500, USER: 200 },
  PROBABILITIES: { GEOMETRY_CHECK: 0.3, BEAM_CHECK: 0.4, WARNING_STATUS: 0.1 },
};
```

These appear to be remnants from when the API was mocked. They are no longer referenced anywhere in the codebase.

**Recommendation:** Remove them to avoid confusion.

### M2. `selectedMachineId` Uses `localStorage` for Cross-Page State

**Files:** `app/page.tsx:29`, `app/results/page.tsx:201-209`, `hooks/useResultDetailData.ts:24-27`

The selected machine ID is passed between pages via `localStorage` (and sometimes `sessionStorage`). This creates a fragile implicit contract between pages.

**Recommendation:** For a Next.js app, consider using URL search parameters consistently (you already do this for `machineId` in the result-detail page), or a lightweight state management solution. URL params are preferable because they make the page bookmarkable and shareable.

### M3. Date Handling Inconsistencies

Multiple places format dates manually instead of using a shared utility:

- `results/page.tsx:153-158` - local `formatDate` function
- `result-detail/page.tsx:336-341` - duplicated `formatDateStr` function
- `hooks/useResultDetailData.ts:33-37` - inline date formatting
- `lib/services/graphService.ts:30-35` - `formatDateForInput`

**Recommendation:** Create a shared `lib/utils/date.ts` with standard formatting functions.

### M4. Unnecessary `try/catch` That Just Re-Throws

**File:** `lib/api.ts:75-77`

```typescript
} catch (err) {
    throw err;
}
```

This pattern appears in `fetchMachines`, `fetchUpdates`, `fetchBeamTypes`, `fetchBeams`, and `fetchGeoChecks`. A catch block that only re-throws the error adds no value and increases nesting depth.

**Recommendation:** Remove the try/catch wrappers from functions that don't add error handling logic. If you want centralized error logging, add it to the `safeFetch` wrapper instead.

### M5. `applyTheme()` Is a No-Op

**File:** `lib/settings.ts:211-219`

```typescript
export const applyTheme = (): void => {
  if (typeof window === 'undefined') return;
  const root = document.documentElement;
  // Force light mode
  root.classList.remove('dark');
};
```

This function always forces light mode, regardless of the `theme` setting. Meanwhile, `layout.tsx:46-49` has an inline script that applies the dark theme from localStorage. The settings UI says "The application is locked to Light mode" but the code still reads/writes theme settings.

**Recommendation:** Either fully implement dark mode or remove all the theme switching code. The current state is confusing - there's theme infrastructure (CSS variables, dark mode classes throughout settings page) that doesn't work.

### M6. Report Generation Button Label Says "Save" Not "Generate"

**File:** `components/results/ReportGenerationModal.tsx:143`

```tsx
<Button onClick={onSave}>Save</Button>
```

The modal is titled "Generate Report" but the action button says "Save," which is misleading since it triggers a PDF download, not a save operation.

### M7. Unused Imports in `useResultDetailData.ts`

**File:** `hooks/useResultDetailData.ts:3-5`

```typescript
import { fetchBeams, fetchGeoChecks, handleApiError } from '../lib/api';
import { mapBeamsToResults, mapGeoCheckToResults } from '../lib/transformers/resultTransformers';
import type { CheckResult } from '../models/CheckResult';
```

None of these imports are used in the hook. They appear to be leftovers from a refactoring.

### M8. The `eslint-disable` Comments Warrant Attention

Multiple `eslint-disable` comments suppress potentially important warnings:
- `api.ts:13` - `@typescript-eslint/no-explicit-any` on `toCamelCase`
- `results/page.tsx:311` - `react-hooks/exhaustive-deps` on the results loading effect
- `result-detail/page.tsx:67` - `react-hooks/set-state-in-effect`
- `graphService.ts:40` - `@typescript-eslint/no-unused-vars`

The `react-hooks/exhaustive-deps` suppression on `results/page.tsx:311` is particularly concerning because the `resultsCache` dependency is intentionally omitted. Stale closure bugs in this caching logic could cause subtle data display issues.

### M9. Dynamic Tailwind Classes Won't Work

**File:** `app/results/page.tsx:584`

```tsx
className={`p-2 min-h-[${CALENDAR_CONSTANTS.MIN_CALENDAR_HEIGHT}px]...`}
```

Tailwind CSS purges unused classes at build time. Dynamically constructed class names like `min-h-[${value}px]` will not be included in the output CSS. This specific class will have no effect in production.

**Recommendation:** Use a static class (`min-h-[80px]`) or apply the value via inline `style`:
```tsx
style={{ minHeight: `${CALENDAR_CONSTANTS.MIN_CALENDAR_HEIGHT}px` }}
```

### M10. `safeFetch` Silently Swallows JSON Parse Errors

**File:** `lib/api.ts:55`

```typescript
return res.json().catch(() => null);
```

If the server returns a 200 with malformed JSON, `safeFetch` returns `null` instead of throwing an error. This could mask backend bugs where an endpoint returns unexpected content.

**Recommendation:** Let the JSON parse error propagate, or at least log it:
```typescript
return res.json().catch((err) => {
  console.error('Failed to parse JSON response:', err);
  return null;
});
```

---

## 5. Positive Callouts

### P1. Clean Separation of Concerns in Data Transformation

The `lib/transformers/resultTransformers.ts` file cleanly separates raw API data from display-ready structures. The `mapBeamsToResults()` and `mapGeoCheckToResults()` functions create a clear boundary between backend data formats and UI data contracts. This makes the codebase maintainable and testable.

### P2. Smart Results Caching with Prefetching

The `results/page.tsx` implements a client-side cache with neighboring month prefetching (lines 268-306). This shows good UX thinking - when a user navigates between months, the data is likely already loaded. The `fetchingRef` prevents duplicate concurrent requests for the same month.

### P3. Well-Structured Component Library

The UI components follow shadcn/ui conventions properly with clean barrel exports via `components/ui/index.ts`. The components are properly typed with TypeScript interfaces and use Radix UI primitives for accessibility.

### P4. Comprehensive GeoCheck Model

The `GeoCheck` interface (`models/GeoCheck.ts`) thoroughly models the Varian MPC geometry check data structure, covering isocenter, collimation, gantry, couch, MLC leaves, backlash, jaws, and jaw parallelism. This is a well-researched mapping of the MPC data format.

### P5. DOC Factor Management UI

The `DocFactorSettings.tsx` component implements a thoughtful stepped workflow for creating DOC factors: select beam type, pick measurement date, choose a specific beam check, enter measured absolute value, see the calculated factor, and set a validity start date. The progressive disclosure pattern (each step reveals the next) prevents user error.

### P6. OpenAPI Specification

Having an `api.yaml` with a full OpenAPI 3.0 specification is good practice. It serves as living documentation for the API contract and can be used to generate client SDKs or test stubs.

### P7. Proper Use of React Patterns

- `useMemo` is used appropriately for expensive computations (beam/geo result mapping, graph data transformation)
- `useCallback` prevents unnecessary re-renders in the DOC factor loading
- The `Suspense` wrapper on `ResultDetailPage` handles the `useSearchParams()` requirement correctly
- The `ThresholdProvider` context pattern avoids prop drilling for threshold data

### P8. Graph Baseline Comparison Feature

The `GraphSection.tsx` baseline computation is well-implemented. It supports both date-based and manual baseline modes, correctly computes deltas, and handles edge cases like the baseline date falling outside the visible range. The informational banner explaining what the baseline means is a good UX touch.

---

## Summary Table

| Category | Critical | Important | Minor |
|----------|----------|-----------|-------|
| Authentication/Security | 2 (C1, C2) | 0 | 0 |
| Clinical Correctness | 2 (C3, C4) | 1 (I6) | 0 |
| Code Quality | 0 | 4 (I3, I4, I8, I9) | 6 (M1-M5, M7) |
| Testing | 0 | 1 (I1) | 0 |
| API Design | 0 | 1 (I2) | 1 (M4) |
| UX/Reliability | 0 | 2 (I5, I7) | 3 (M6, M8, M9) |
| Infrastructure | 0 | 1 (I10) | 1 (M10) |
| **Total** | **4** | **10** | **11** |

---

## Recommended Prioritization for Final Month

**Week 1:** C1 (authentication), C2 (authorization), C3 (DOC validation)
**Week 2:** C4 (units documentation), I1 (tests for transformers), I2 (API cleanup)
**Week 3:** I3 (remove debug logs), I5 (hardcoded fallbacks), I7 (approval UX)
**Week 4:** Polish, documentation, and remaining minor issues

The critical items (C1-C4) must be addressed before any clinical use. The important items significantly improve code quality and maintainability. The minor items are opportunities for improvement that demonstrate professional engineering practice.
