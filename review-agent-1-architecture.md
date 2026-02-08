# Agent 1: Architecture & Project Structure Review

## Summary

This is a well-structured Next.js 16 / React 19 frontend for a medical physics MPC dashboard. The team has made good layering decisions (models, services, transformers, hooks, pages) and uses TypeScript throughout. However, several architectural issues need attention before delivery: a 674-line monolithic API module with duplicated type definitions, a hardcoded mock user bypassing authentication, inconsistent API parameter naming conventions between the frontend and backend spec, no test infrastructure, no CI/CD or containerization, and dead/vestigial code from earlier development phases. The bones of the project are solid -- most of what follows is tightening up what already works.

## Findings

### [CRITICAL] Hardcoded mock user in `fetchUser` bypasses all authentication

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/lib/api.ts`, lines 128-135
- **Issue:** The `fetchUser` function always returns a hardcoded mock admin user (`{ id: 'mock-user-stephen', name: 'Stephen', role: 'Admin' }`). This means the approval workflow -- the safety-critical feature of this application -- has no real identity behind it. Every approval is attributed to "Stephen" regardless of who is actually using the system. The comment says "Pending real auth integration" but the OpenAPI spec defines a `/login` endpoint and `bearerAuth` security scheme, suggesting the backend supports authentication.
- **Recommendation:** Before delivery, integrate with the backend `/login` endpoint. At minimum, wire up Supabase Auth (already a dependency) or the backend JWT flow. If real auth truly cannot ship in time, make it impossible to miss: throw an error in production builds or display a prominent banner indicating mock mode.
- **Code example:**
```typescript
// BEFORE (current):
export const fetchUser = async () => {
  return { id: 'mock-user-stephen', name: 'Stephen', role: 'Admin' };
};

// AFTER (minimum viable):
export const fetchUser = async () => {
  if (API_BASE) {
    const url = `${API_BASE.replace(/\/$/, '')}/login/me`; // or appropriate endpoint
    return await safeFetch(url);
  }
  if (supabase) {
    const { data: { user }, error } = await supabase.auth.getUser();
    if (error || !user) return null;
    return { id: user.id, name: user.user_metadata?.name, role: user.user_metadata?.role };
  }
  console.warn('Auth not configured');
  return null;
};
```

### [CRITICAL] No test infrastructure exists

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/package.json` (entire file)
- **Issue:** There are no test dependencies (no Jest, Vitest, React Testing Library, Cypress, or Playwright), no test scripts in `package.json`, and no test files anywhere in the project. For a medical physics application where incorrect data display could affect patient safety decisions, this is a significant gap. The approval workflow, threshold evaluation logic in `resultTransformers.ts`, and the `toCamelCase` key-mapping function are all critical paths that have zero automated verification.
- **Recommendation:** At minimum, add unit tests for `resultTransformers.ts` (the `mapBeamsToResults` and `mapGeoCheckToResults` functions) and `api.ts` (the `toCamelCase` helper). Vitest integrates well with Next.js. Even 10-15 focused tests on the data transformation layer would significantly improve confidence.
- **Code example (package.json additions):**
```json
{
  "scripts": {
    "test": "vitest",
    "test:coverage": "vitest --coverage"
  },
  "devDependencies": {
    "vitest": "^3.0.0",
    "@testing-library/react": "^16.0.0"
  }
}
```

### [IMPORTANT] Monolithic 674-line `api.ts` with duplicated type definitions

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/lib/api.ts`, lines 1-674
- **Issue:** This single file contains all API functions for beams, geochecks, machines, updates, thresholds, DOC factors, reports, and authentication. It also defines inline TypeScript interfaces (`Threshold` at line 312, `DocFactor` at line 437, `BeamCheckOption` at line 454, `BeamVariantWithId` at line 461, `ReportRequest` at line 387) that duplicate or conflict with models already defined in `/models/Threshold.ts`. For example, the `Threshold` interface in `api.ts` has `value: number` (required) while `/models/Threshold.ts` has `value?: number` (optional). This creates subtle bugs and makes it unclear which is the source of truth.
- **Recommendation:** Split `api.ts` into domain-specific modules (e.g., `lib/api/beams.ts`, `lib/api/geochecks.ts`, `lib/api/thresholds.ts`, `lib/api/machines.ts`) with a barrel `lib/api/index.ts` re-exporting everything. Move the inline interfaces to the `/models/` directory and import from there. Pick one canonical `Threshold` type.
- **Code example (suggested structure):**
```
lib/api/
  index.ts          // re-exports all API functions
  client.ts         // safeFetch, toCamelCase, API_BASE
  beams.ts          // fetchBeams, approveBeams, fetchBeamTypes, etc.
  geochecks.ts      // fetchGeoChecks, approveGeoChecks
  thresholds.ts     // fetchThresholds, saveThreshold
  machines.ts       // fetchMachines
  docfactors.ts     // fetchDocFactors, createDocFactor, etc.
  reports.ts        // generateReport
  auth.ts           // fetchUser (with real auth)
```

### [IMPORTANT] Inconsistent API query parameter naming conventions

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/lib/api.ts`, lines 171-178 vs 282-289; `/home/user/MPC-Plus-Frontend/mpc-plus/api.yaml`, lines 317-350 vs 667-706
- **Issue:** The `/beams` endpoint uses camelCase parameters (`machineId`, `startDate`, `endDate`) while the `/geochecks` endpoint uses kebab-case parameters (`machine-id`, `start-date`, `end-date`). This inconsistency exists in both the OpenAPI spec and the frontend code. It forces every developer touching the API to remember which convention applies to which resource.
- **Recommendation:** Standardize on one convention (camelCase is more natural in JavaScript/TypeScript). Coordinate with the backend team to align the `/geochecks` parameters to camelCase, or if the backend cannot change, document the inconsistency clearly in the OpenAPI spec description.

### [IMPORTANT] Duplicate `searchParams.set` calls in `fetchBeams` and `fetchGeoChecks`

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/lib/api.ts`, lines 176-179 and 286-289
- **Issue:** Both `startDate` and `endDate` are set twice on the URL search params:
  ```typescript
  if (params.startDate) url.searchParams.set('startDate', params.startDate);
  if (params.endDate) url.searchParams.set('endDate', params.endDate);
  if (params.startDate) url.searchParams.set('startDate', params.startDate); // duplicate
  if (params.endDate) url.searchParams.set('endDate', params.endDate);       // duplicate
  ```
  While this does not cause a functional bug (the second set overwrites the first with the same value), it indicates copy-paste code that was not cleaned up and suggests the code was not carefully reviewed.
- **Recommendation:** Remove the duplicate lines (lines 178-179 in `fetchBeams`, lines 288-289 in `fetchGeoChecks`).

### [IMPORTANT] API endpoint mismatch: frontend calls `/beams/accept` but spec defines `/beams/approve`

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/lib/api.ts`, line 204; `/home/user/MPC-Plus-Frontend/mpc-plus/api.yaml`, line 451
- **Issue:** The `approveBeams` function calls `${API_BASE}/beams/accept` and `approveGeoChecks` calls `${API_BASE}/geochecks/accept`, but the OpenAPI spec defines the endpoint as `/beams/approve` (line 451). Similarly, the `/geochecks/accept` endpoint does not appear in the spec at all. If the backend follows the spec, these calls will 404. If the backend was changed to use `/accept`, the spec is stale.
- **Recommendation:** Verify with the backend team which endpoint name is correct and update either the spec or the frontend code to match. Also add the geochecks approval endpoint to the API spec.

### [IMPORTANT] No CI/CD pipeline, no Dockerfile, no deployment configuration

- **Location:** Entire repository (no `.github/workflows/`, no `Dockerfile`, no `vercel.json`, no `Makefile`)
- **Issue:** The only deployment guidance is the stock Next.js README mentioning Vercel, and the project README gives only `npm run dev` instructions. There is no way for the next team or the client to reliably build and deploy this application. The `package.json` has `build` and `start` scripts but no documentation on required environment variables, database setup, or backend connectivity.
- **Recommendation:** At minimum, create a `.env.example` file documenting the required environment variables (`NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`). Ideally, add a simple Dockerfile and a GitHub Actions workflow that runs `npm run build` and `npm run lint` on every PR. Even a 10-line workflow prevents broken builds from being merged.
- **Code example (.env.example):**
```bash
# Backend API URL (required for production)
NEXT_PUBLIC_API_URL=https://your-backend.example.com/api

# Supabase (optional fallback data source)
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your-anon-key-here
```

### [IMPORTANT] Dead/vestigial code: `API_CONSTANTS` with mock delays and probabilities

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/constants/ui.ts`, lines 84-96
- **Issue:** `API_CONSTANTS` contains `DELAYS` (1000ms, 500ms, 200ms) and `PROBABILITIES` (0.3, 0.4, 0.1) that were clearly used for mock data generation during prototyping. These are no longer referenced anywhere in the active codebase but remain in the constants file, which can confuse future maintainers into thinking mock data is still used somewhere.
- **Recommendation:** Remove `API_CONSTANTS` from `constants/ui.ts` entirely. If mock/demo functionality is desired, move it to a dedicated `lib/mocks/` directory that is clearly separate from production code.

### [IMPORTANT] Unused imports in `useResultDetailData` hook

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/hooks/useResultDetailData.ts`, lines 1-5
- **Issue:** The hook imports `useState, useEffect, useCallback` from React, and `fetchBeams, fetchGeoChecks, handleApiError` from the API module, plus `mapBeamsToResults, mapGeoCheckToResults` from transformers, and `CheckResult` type -- but only uses `useState` and `useRouter`/`useSearchParams`. The `useEffect`, `useCallback`, and all API/transformer imports are unused. This suggests the hook was refactored (data fetching moved to `useGraphData`) but the imports were never cleaned up.
- **Recommendation:** Remove all unused imports. Enable the `no-unused-vars` ESLint rule for imports (or ensure `eslint-config-next` catches these). Running `npm run lint` should flag these.

### [IMPORTANT] `graphService.ts` uses `any[]` return types, losing type safety

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/lib/services/graphService.ts`, lines 70-76
- **Issue:** The `fetchGraphData` function returns `{ graphData: GraphDataPoint[]; beams: any[]; geoChecks: any[]; }`. The comment on line 70-76 even acknowledges this: "Using any[] temporarily, should be Beam[]..." This `any` propagates to `useGraphData.ts` (line 7-8: `useState<any[]>([])`), which means the entire graph data pipeline has no type checking on beam and geochecks data.
- **Recommendation:** Import `Beam` from `../../models/Beam` and `GeoCheck` from `../../models/GeoCheck`, and use `CheckGroup[]` and `GeoCheck[]` as the return types. Also update `useGraphData.ts` accordingly.
- **Code example:**
```typescript
// BEFORE:
beams: any[];
geoChecks: any[];

// AFTER:
import type { CheckGroup } from '../../models/CheckGroup';
import type { GeoCheck } from '../../models/GeoCheck';

beams: CheckGroup[];
geoChecks: GeoCheck[];
```

### [IMPORTANT] Dual data source architecture (REST + Supabase) creates maintenance burden

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/lib/api.ts`, every API function (e.g., lines 58-78, 80-97, 168-199)
- **Issue:** Every API function contains an `if (API_BASE) { ... } if (supabase) { ... } return []` three-branch pattern. The Supabase fallback has divergent behavior in several places: `fetchBeams` via Supabase does not support grouping (line 191-192), `fetchBeamVariantsWithIds` (line 656-673) only works with Supabase and has no REST path, and the `toCamelCase` transform is applied inconsistently (some Supabase paths apply it, some do not). This dual-path architecture doubles the surface area for bugs.
- **Recommendation:** Decide on one primary data access path before delivery. If the backend API is the intended production path, mark the Supabase paths explicitly as development-only with clear console warnings, or remove them entirely. If Supabase is the production database, generate a proper client from the schema rather than hand-coding queries. The `fetchBeamVariantsWithIds` function being Supabase-only suggests the REST API may be incomplete; coordinate with the backend team.

### [IMPORTANT] `toCamelCase` key transform applied inconsistently across API functions

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/lib/api.ts`, lines 14-34
- **Issue:** The `toCamelCase` helper is applied to REST responses in `fetchBeams` (line 181), `approveBeams` (line 210), `fetchGeoChecks` (line 291), `fetchThresholds` (line 326), `saveThreshold` (line 351), and `fetchDocFactors` (line 485). However, it is NOT applied to `fetchMachines` (line 63), `fetchUpdates` (line 84), `fetchResults` (line 106), `fetchBeamTypes` (line 143), or `fetchBeamChecksForDate` (line 621). If the backend returns PascalCase or snake_case keys for those endpoints (which the OpenAPI spec's PascalCase property names suggest it does), these functions will return data with mismatched key casing, causing undefined property access bugs in the UI.
- **Recommendation:** Apply `toCamelCase` consistently to all REST responses in `safeFetch` itself, rather than selectively in each function. This ensures every response goes through the same normalization.
- **Code example:**
```typescript
// Centralized in safeFetch:
const safeFetch = async (input: RequestInfo, init?: RequestInit) => {
  const headers = new Headers(init?.headers as HeadersInit);
  const supabaseKey = process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY;
  if (supabaseKey) headers.set('apikey', supabaseKey);

  const res = await fetch(input, { ...(init || {}), headers });
  if (!res.ok) {
    const text = await res.text().catch(() => res.statusText);
    throw new Error(`${res.status} ${res.statusText}: ${text}`);
  }
  const json = await res.json().catch(() => null);
  return json ? toCamelCase(json) : null; // Always normalize
};
```

### [MINOR] `try/catch` blocks that just rethrow serve no purpose

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/lib/api.ts`, lines 75-77, 94-96, 152-154, 196-198, 306-308
- **Issue:** Several API functions wrap their body in `try { ... } catch (err) { throw err; }` with no logging, no transformation, and no cleanup. This is a no-op that adds nesting without value. Some functions do add `console.error` before rethrowing (e.g., `approveBeams`, `fetchThresholds`), which is at least useful for debugging.
- **Recommendation:** Either remove the try/catch entirely (errors will propagate naturally) or add consistent `console.error` logging in every catch block for debugging. Pick one pattern and apply it everywhere.

### [MINOR] `tsconfig.json` has duplicate entries in `include` array

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/tsconfig.json`, lines 38-39
- **Issue:** The `include` array contains `".next\\dev/types/**/*.ts"` twice (lines 38-39), and also has both forward-slash and backslash variants for the same path (lines 36 and 38). The backslash variant is Windows-specific path syntax that will not match on Linux/macOS builds, and the duplication serves no purpose.
- **Recommendation:** Remove the duplicate entries and the Windows-style backslash paths. The standard Next.js include list is sufficient.

### [MINOR] `safeFetch` silently returns `null` on non-JSON responses

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/lib/api.ts`, line 55
- **Issue:** `return res.json().catch(() => null);` means that if the server returns a 200 OK with an HTML error page, an empty body, or malformed JSON, the function silently returns `null`. Callers like `fetchMachines` then return `null` as `MachineType[]`, which will crash downstream code expecting an array.
- **Recommendation:** Distinguish between expected empty responses (e.g., 204 No Content) and unexpected parse failures. At minimum, log a warning when JSON parsing fails on a 200 response.

### [MINOR] `.gitignore` contains irrelevant C#, Python, and .NET patterns

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/.gitignore`, lines 43-157
- **Issue:** This is a Next.js/TypeScript frontend repository, but the `.gitignore` contains extensive C# build artifacts (`*.dll`, `*.exe`, `[Bb]in/`, `[Oo]bj/`), Python artifacts (`__pycache__/`, `*.py[cod]`, `venv/`), and .NET tool configs. This was likely copied from the backend repo. While harmless, it adds 100+ irrelevant lines that make the file harder to maintain.
- **Recommendation:** Trim the `.gitignore` to only Next.js/Node.js relevant patterns. Keep the `.env*` exclusion (which is correct and important).

### [MINOR] OpenAPI spec has placeholder values that should be updated

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/api.yaml`, lines 6-13
- **Issue:** The spec contains `email: support@example.com`, `url: https://api.example.com/v1`, and `url: https://staging-api.example.com/v1` as server URLs. These placeholder values indicate the spec has not been updated to reflect actual deployment URLs.
- **Recommendation:** Update the server URLs to real values, or if the URLs are environment-dependent, document that the URLs are placeholders and how to configure the actual values.

### [MINOR] Settings page saves thresholds sequentially with N+1 API calls

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/app/settings/page.tsx`, lines 343-406 (handleSaveThresholds) and lines 409-440 (handleSaveForAllBeams)
- **Issue:** When saving thresholds, the code loops over every metric and calls `await saveThreshold(newItem)` individually inside the loop. For "Save for All Beams" with 10 beam variants and 3 metrics each, this makes 30 sequential HTTP requests. This creates poor UX (long save times) and is fragile (partial saves if one request fails mid-loop).
- **Recommendation:** Add a batch endpoint to the backend API (`POST /thresholds/batch`) that accepts an array of thresholds. Alternatively, use `Promise.all()` for parallel execution, though that increases server load. At minimum, wrap the loop in a single error boundary that reports which thresholds failed.

### [MINOR] `next.config.ts` is completely empty

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/next.config.ts`, lines 1-7
- **Issue:** The Next.js configuration file has no settings. Notably, there is no `images` domain configuration (needed if the `/image` endpoint serves external images), no CSP headers, and no API rewrites that could proxy backend calls (which would solve CORS issues and hide the backend URL from the browser).
- **Recommendation:** Consider adding `rewrites()` to proxy `/api/*` requests to the backend, which eliminates CORS configuration and avoids exposing backend URLs to the client. Also consider `headers()` for Content-Security-Policy.

### [MINOR] State passed via `localStorage` and `sessionStorage` between pages instead of URL params

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/app/page.tsx`, lines 28-29; `/home/user/MPC-Plus-Frontend/mpc-plus/hooks/useResultDetailData.ts`, lines 22-27
- **Issue:** The selected machine ID is stored in `localStorage` on the dashboard and read from `localStorage` on the results page, with `sessionStorage` as an additional fallback in the result detail hook. This makes URLs non-shareable (two users clicking the same link may see different machines) and creates coupling between pages through global mutable state.
- **Recommendation:** The result-detail page already partially supports URL params (line 24: `searchParams.get('machineId')`). Complete the transition by always passing `machineId` as a URL query parameter. Use `localStorage` only as a "remember last selection" convenience, not as the primary state-passing mechanism.

### [POSITIVE] Clean layered architecture with separation of concerns

- **Location:** Project-wide directory structure
- **Issue:** The project demonstrates good architectural thinking: `models/` for TypeScript interfaces, `lib/transformers/` for data transformation logic, `lib/services/` for business logic, `hooks/` for React state management, `components/` with domain-specific subdirectories (`ui/`, `dashboard/`, `results/`, `settings/`), and `constants/` for string literals. This makes the codebase navigable and each layer testable in isolation.
- **Recommendation:** Continue this pattern as you add features. Consider adding a `lib/api/` subdirectory (as noted above) to complete the layering.

### [POSITIVE] Proper use of React Context for cross-cutting concerns

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/lib/context/ThresholdContext.tsx`, lines 1-101; `/home/user/MPC-Plus-Frontend/mpc-plus/app/layout.tsx`, lines 67-69
- **Issue:** The `ThresholdProvider` wraps the app at the root layout level, fetches thresholds once, and provides a `getThreshold()` lookup function and `refreshThresholds()` to any component. This avoids prop-drilling and redundant API calls. The `useThresholds()` hook properly validates it is called within the provider.
- **Recommendation:** This is a good pattern. Consider applying it to machines data as well, since machines are fetched independently on the dashboard, results, and settings pages.

### [POSITIVE] TypeScript models mirror OpenAPI spec faithfully

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/models/` (all files)
- **Issue:** The TypeScript interfaces in the `models/` directory closely match the OpenAPI component schemas. Field names, types, and optionality are generally consistent. The `GeoCheck` model is particularly thorough, covering all 30+ measurement fields.
- **Recommendation:** Consider auto-generating these types from the OpenAPI spec using a tool like `openapi-typescript` to prevent drift as the API evolves.

### [POSITIVE] Barrel exports for constants and models

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/constants/index.ts`; `/home/user/MPC-Plus-Frontend/mpc-plus/models/index.ts`
- **Issue:** Both the `constants/` and `models/` directories use index files for clean re-exports, enabling `import { UI_CONSTANTS } from '../constants'` rather than reaching into specific files.
- **Recommendation:** Extend this pattern to `components/` (already done via `components/ui/index.ts`) and eventually to `lib/api/` when it is split.

### [POSITIVE] Intelligent prefetching in calendar view

- **Location:** `/home/user/MPC-Plus-Frontend/mpc-plus/app/results/page.tsx`, lines 267-306
- **Issue:** The results page prefetches neighboring months (plus/minus 3 months) in the background when a month is selected, using a `fetchingRef` to prevent duplicate concurrent requests and a `resultsCache` to store results. This is thoughtful UX engineering that makes month navigation feel instant.
- **Recommendation:** This is well done. Consider adding a cache size limit or TTL to prevent unbounded memory growth in long sessions.
