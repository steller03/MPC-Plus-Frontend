# Agent 3: Security & Input Validation Review

## Summary

This medical application has **critical security gaps** that must be resolved before clinical deployment. The most severe issue is a completely mocked authentication system (`fetchUser()` returns a hardcoded admin user), meaning there is zero authentication, zero authorization, and no audit trail for clinical approvals. Combined with unauthenticated Supabase direct-write access, client-side threshold storage in localStorage, and the absence of CORS/CSP/security headers, the application is currently unsuitable for any environment where data integrity or regulatory compliance matters. The OpenAPI spec defines bearer JWT authentication, but the frontend implements none of it.

## Findings

### [CRITICAL] No authentication -- fetchUser() returns hardcoded mock admin
- **Location:** `mpc-plus/lib/api.ts`, lines 128-135
- **Issue:** The `fetchUser()` function unconditionally returns a hardcoded mock user object `{ id: 'mock-user-stephen', name: 'Stephen', role: 'Admin' }`. There is no login flow, no session management, no token exchange, and no credential verification anywhere in the frontend. Every user of the application is automatically treated as an admin named "Stephen."
- **Attack scenario:** Any person who can access the application URL can perform every action, including approving clinical QA results. In a hospital network environment, this means any device on the network can approve radiation therapy machine checks with no authentication. There is no way to determine who actually performed an approval, destroying the audit trail required under 21 CFR Part 11.
- **Recommendation:** Integrate real authentication before clinical use. The OpenAPI spec at `mpc-plus/api.yaml` (lines 260-294) already defines a `/login` endpoint with username/password and JWT token response. The frontend must implement:
  1. A login page that calls the `/login` endpoint
  2. Session management storing the JWT (preferably in an httpOnly cookie, not localStorage)
  3. Token injection into all API calls via the `Authorization: Bearer <token>` header
  4. Token refresh/expiration handling
  5. A protected route wrapper that redirects unauthenticated users to login

### [CRITICAL] No authorization enforcement -- any user can approve clinical results
- **Location:** `mpc-plus/app/result-detail/page.tsx`, lines 290-323 (`handleApproveAll`); `mpc-plus/lib/api.ts`, lines 201-236 (`approveBeams`), lines 238-268 (`approveGeoChecks`)
- **Issue:** The approval workflow has no role-based access control. The `handleApproveAll` function on line 292 checks `if (!user)` but `user` is always the hardcoded mock. The `approvedBy` field sent to the API is just the mock user's display name (line 305: `user.name || user.id`), which is a plain string with no cryptographic binding to an authenticated identity. There is no server-side verification that the approving user is a qualified medical physicist. In the Supabase fallback path (lines 218-225), the frontend directly writes `approved_by` and `approved_date` to the database with no server-side gating.
- **Attack scenario:** An attacker (or even an unauthorized but well-meaning staff member) could approve beam or geometry checks by calling `approveBeams(['any-beam-id'], 'Dr. Smith')` from the browser console, forging any approver identity. The approval would be recorded as signed off by "Dr. Smith" without any authentication proof. This directly violates 21 CFR Part 11 requirements for electronic signatures being linked to unique, verified individuals.
- **Recommendation:**
  1. Remove the mock `fetchUser()` and integrate real authentication
  2. The approval endpoints should accept only authenticated requests and extract the approver identity from the server-side session/JWT -- never from client-supplied `approvedBy` strings
  3. Add role-based authorization so only users with a "Medical Physicist" or equivalent role can approve
  4. Consider implementing electronic signature (password re-entry at time of approval) per 21 CFR Part 11

### [CRITICAL] Supabase direct-write from frontend without Row Level Security awareness
- **Location:** `mpc-plus/lib/api.ts`, lines 218-225 (beams update), lines 250-258 (geochecks update), lines 354-377 (threshold upsert); `mpc-plus/lib/supabaseClient.ts`, lines 1-18
- **Issue:** When the REST API backend is unavailable (i.e., `API_BASE` is empty), the frontend falls back to direct Supabase client operations using only the publishable (anon) key. The code performs `.update()`, `.upsert()`, and `.select()` operations directly against tables including `beams`, `geochecks`, `thresholds`, and `doc`. There is no evidence in the frontend code that Row Level Security (RLS) policies are configured on these tables. The Supabase anon key by itself provides no user-level authorization without RLS and authenticated sessions.
- **Attack scenario:** If RLS is not enabled on the Supabase project (or if policies are permissive for the anon role), anyone with the publishable Supabase URL and anon key (both exposed as `NEXT_PUBLIC_*` environment variables, visible in the browser bundle) could directly query or modify any row in the database using the Supabase client library or raw PostgREST API calls. An attacker could modify beam measurement values, fabricate approvals, change thresholds, or delete DOC factors.
- **Recommendation:**
  1. Enable RLS on all tables in Supabase and create policies that restrict writes to authenticated users with appropriate roles
  2. Eliminate the direct Supabase write fallback from the frontend entirely; all mutations should go through the authenticated REST API backend which can enforce business rules
  3. If the Supabase fallback must remain for reads, ensure the anon key only has SELECT permissions via RLS

### [CRITICAL] Approval identity is a client-supplied freeform string
- **Location:** `mpc-plus/lib/api.ts`, lines 201-236 (`approveBeams`); `mpc-plus/app/result-detail/page.tsx`, line 305
- **Issue:** The `approvedBy` parameter in `approveBeams(beamIds, approvedBy)` and `approveGeoChecks(geoCheckIds, approvedBy)` is a plain string passed from the client. On line 305 of `result-detail/page.tsx`, this is populated as `user.name || user.id`. Since `user.name` is always the mock string "Stephen", every approval is recorded under the same fake name. Even if authentication were implemented, sending the approver's identity as a client-supplied string is insecure because clients can modify it.
- **Attack scenario:** A malicious user could intercept the POST request to `/beams/accept` and change the `approvedBy` field to any name, such as `"Dr. Chief Medical Physicist"`, creating a fraudulent audit record that misattributes the approval. This directly undermines the integrity of the electronic signature system.
- **Recommendation:** The backend API must derive the approver identity from the authenticated session (e.g., JWT claims), not from a client-supplied field. The `approvedBy` field should be removed from the request body; instead, the backend should extract the user ID/name from the bearer token and record it server-side. The frontend should only send the beam/geocheck IDs.

### [CRITICAL] No audit trail for approvals or data modifications
- **Location:** `mpc-plus/lib/api.ts`, lines 201-268 (approve functions); `mpc-plus/app/result-detail/page.tsx`, lines 290-323; `mpc-plus/lib/api.ts`, lines 342-384 (threshold save), lines 551-608 (DOC factor CRUD)
- **Issue:** There is no logging, audit trail, or history of who approved what and when beyond the `approved_by` and `approved_date` fields on the records themselves. There is no immutable audit log. Threshold modifications, DOC factor creation/deletion, and approval changes are all fire-and-forget operations with no revision history. If an approval is made in error or a threshold is changed, there is no way to trace back who made the change or what the previous value was.
- **Attack scenario:** A user (or attacker) could modify a threshold to a dangerously permissive value (e.g., changing beam output tolerance from 3% to 30%), causing failing results to appear as passing. Without an audit trail, no one would know the threshold was changed, when, or by whom. This could lead to an unsafe linac being used for patient treatment.
- **Recommendation:**
  1. Implement an immutable audit log table that records every state-changing action (approval, threshold change, DOC factor CRUD) with timestamp, user identity, previous value, and new value
  2. The audit log should be append-only with no UPDATE or DELETE permissions
  3. Provide an audit history view in the UI for compliance review

### [IMPORTANT] OpenAPI spec declares bearer JWT auth but frontend implements none of it
- **Location:** `mpc-plus/api.yaml`, lines 1302-1309 (securitySchemes); `mpc-plus/lib/api.ts`, lines 41-56 (`safeFetch`)
- **Issue:** The API specification defines a global `bearerAuth` security scheme (JWT bearer tokens) applied to all endpoints. However, the `safeFetch()` function in `api.ts` only injects the Supabase `apikey` header -- it never sends an `Authorization: Bearer <token>` header. This means the frontend cannot communicate with an API backend that actually enforces the documented security scheme.
- **Attack scenario:** If the backend is deployed with authentication enforcement (as documented), the frontend would simply fail with 401 errors. If the backend is deployed without enforcement (to make the frontend work), then all API endpoints are unprotected and anyone who discovers the API URL can read and modify all clinical data.
- **Recommendation:** Add JWT token management to `safeFetch()`:
  ```typescript
  const safeFetch = async (input: RequestInfo, init?: RequestInit) => {
    const headers = new Headers(init?.headers as HeadersInit);
    const token = getAuthToken(); // from secure session storage
    if (token) {
      headers.set('Authorization', `Bearer ${token}`);
    }
    // ... rest of function
  };
  ```

### [IMPORTANT] Thresholds stored in localStorage can be tampered with to alter clinical display
- **Location:** `mpc-plus/lib/settings.ts`, lines 108-144 (`getSettings`), line 152 (`saveSettings`); `mpc-plus/app/layout.tsx`, lines 37-66 (inline script reading from localStorage)
- **Issue:** The application stores beam/geometry threshold settings, baseline configurations, graph threshold percentages, and accent colors in `localStorage` under the key `mpc-plus-settings`. These values are read via `JSON.parse()` and used to influence how clinical data is displayed (e.g., which values appear as pass/fail based on threshold boundaries, what the graph threshold bands look like). While server-side thresholds (from the database) are also used, the localStorage settings provide the local override layer.
- **Attack scenario:** A user with browser developer tools access could modify the `mpc-plus-settings` localStorage entry to set all thresholds to extremely high values (e.g., `outputChange: { min: -999, max: 999 }`), making all beam checks appear to pass regardless of actual values. A physicist might then approve results that should have failed, relying on the misleading visual display. Additionally, the inline script in `layout.tsx` (line 42-46) parses localStorage with `JSON.parse()` in a try/catch, which is safe from crashes but the parsed data is used to set DOM properties.
- **Recommendation:**
  1. Treat localStorage settings as user preferences only (theme, colors) and never as clinical decision data
  2. All pass/fail determination should come exclusively from server-side threshold comparison (which appears to be partially implemented via `metricStatuses` from the backend)
  3. Add a visual indicator when locally-configured thresholds differ from server-side thresholds
  4. Consider displaying a banner if threshold data was unable to load from the server

### [IMPORTANT] No CORS, CSP, or security headers configured
- **Location:** `mpc-plus/next.config.ts`, lines 1-7
- **Issue:** The Next.js configuration is entirely empty with no security headers defined. There is no Content-Security-Policy header to prevent XSS via injected scripts. There is no X-Frame-Options or X-Content-Type-Options header. There is no Strict-Transport-Security header to enforce HTTPS. In a medical application that may be deployed on hospital infrastructure, these omissions increase the attack surface.
- **Attack scenario:** Without CSP, an XSS vulnerability (if one exists or is introduced) could exfiltrate clinical data or forge approvals. Without X-Frame-Options, the application could be embedded in an iframe on a malicious site for clickjacking attacks, potentially tricking a physicist into clicking an "Approve" button unknowingly. Without HSTS, users on hospital networks could be subject to SSL stripping attacks.
- **Recommendation:** Add security headers to `next.config.ts`:
  ```typescript
  const nextConfig: NextConfig = {
    async headers() {
      return [
        {
          source: '/(.*)',
          headers: [
            { key: 'X-Frame-Options', value: 'DENY' },
            { key: 'X-Content-Type-Options', value: 'nosniff' },
            { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
            { key: 'Strict-Transport-Security', value: 'max-age=31536000; includeSubDomains' },
            { key: 'Content-Security-Policy', value: "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self' https://fonts.gstatic.com; connect-src 'self' https://*.supabase.co" },
          ],
        },
      ];
    },
  };
  ```

### [IMPORTANT] dangerouslySetInnerHTML in layout.tsx with localStorage data
- **Location:** `mpc-plus/app/layout.tsx`, lines 37-66
- **Issue:** The root layout uses `dangerouslySetInnerHTML` to inject an inline script that reads from `localStorage`, parses it as JSON, and applies CSS properties to `document.documentElement`. While the data source is localStorage (same-origin), the pattern introduces risk: if an attacker can write to localStorage (via XSS or a compromised script on the same origin), the `JSON.parse(settings)` result is used to set CSS custom properties via `style.setProperty()`. Currently the values used are only string CSS properties (theme class and color values), and `style.setProperty` does not execute scripts, so the immediate XSS risk is low. However, the practice of using `dangerouslySetInnerHTML` in a medical application warrants caution.
- **Attack scenario:** If an XSS vulnerability exists elsewhere in the application (or a malicious browser extension is installed), an attacker could write a crafted payload to `localStorage['mpc-plus-settings']`. While the current code only uses the parsed JSON for `classList.add('dark')` and `style.setProperty()`, future modifications could introduce more dangerous operations within this inline script, creating a stored XSS vector.
- **Recommendation:** Replace the `dangerouslySetInnerHTML` approach with a React effect that runs on mount, or use Next.js's `beforeInteractive` script strategy. Validate the structure and types of parsed localStorage data before using it. Consider using a schema validation library (e.g., Zod) to validate the parsed JSON.

### [IMPORTANT] No CSRF protection on state-changing API calls
- **Location:** `mpc-plus/lib/api.ts`, lines 201-268 (approve POST), lines 342-384 (threshold POST), lines 551-608 (DOC factor POST/PUT/DELETE)
- **Issue:** All state-changing operations (approvals, threshold saves, DOC factor CRUD) are performed via `fetch()` with no CSRF token. The `safeFetch()` function (lines 41-56) does not include any anti-CSRF mechanism. While the API uses JSON `Content-Type` (which provides some protection against simple CSRF in modern browsers due to CORS preflight), this is not a complete defense. The Supabase `apikey` header is not a CSRF token -- it is a static value embedded in the client bundle.
- **Attack scenario:** An attacker could host a page that makes a `fetch()` POST request to the API backend (if the backend has permissive CORS). If the physicist's browser has an active session cookie, the request would be authenticated. The attacker could approve beams, modify thresholds, or delete DOC factors without the user's knowledge.
- **Recommendation:** Implement CSRF protection using one of: (1) synchronizer token pattern, (2) double-submit cookie pattern, or (3) rely on strict same-origin CORS enforcement on the backend (verify the backend's CORS configuration rejects cross-origin requests with credentials).

### [IMPORTANT] Approval workflow allows approving FAIL results without additional confirmation
- **Location:** `mpc-plus/app/result-detail/page.tsx`, lines 290-323 (`handleApproveAll`)
- **Issue:** The approval flow filters out already-approved beams (line 301: `.filter(b => !b.approvedBy)`) but does not distinguish between PASS and FAIL results. A user can approve beams or geochecks regardless of their pass/fail status with no additional confirmation dialog or justification required for failing results. The only guard is that the user must "visit" each item in the paginated modal (line 563: `disabled={... || approvalVisitedIndices.size < reviewableItems.length}`), but visiting is just navigating to the page, not acknowledging the failure.
- **Attack scenario:** A physicist quickly clicks through the paginated approval modal, perhaps during a busy shift, and approves results that include failed beam checks. There is no forced acknowledgement of the failure, no required comment/justification, and no secondary confirmation for approving out-of-tolerance results. This could result in patient treatments on a malfunctioning linac.
- **Recommendation:**
  1. If any reviewable item has status FAIL, show an explicit warning dialog requiring the user to acknowledge the failure and optionally provide a justification comment
  2. Consider requiring a separate, more prominent approval workflow for FAIL results (e.g., requiring a supervisor co-signature)
  3. Log failed-but-approved items distinctly in the audit trail

### [IMPORTANT] User menu actions are non-functional stubs
- **Location:** `mpc-plus/components/ui/UserMenu.tsx`, lines 22-24
- **Issue:** All user menu actions (Profile, Settings, Notifications, Help, and critically, **Sign Out / Logout**) just call `console.log()`. The Sign Out button does nothing -- the user cannot log out because there is no authentication to begin with. This is a security concern because if authentication is eventually added, users may believe they have signed out when clicking this button, but their session would remain active.
- **Attack scenario:** Even after real auth is implemented, if the logout handler remains a no-op, a physicist who "signs out" on a shared workstation would leave their session active. The next person using that workstation could approve results under the previous user's identity.
- **Recommendation:** Implement proper logout functionality: clear the session token, revoke the session server-side, and redirect to the login page. Wire the Sign Out button to this function immediately when authentication is implemented.

### [MINOR] No input validation on threshold numeric values
- **Location:** `mpc-plus/app/settings/page.tsx`, lines 646-650, 668-673
- **Issue:** The threshold input fields accept `type="number"` with `step="0.1"` but have no `min`/`max` constraints. A user could enter negative thresholds, zero values, or extremely large values (e.g., 99999) that would effectively disable pass/fail gating for clinical measurements. The values are saved directly to the backend via `saveThreshold()` without validation.
- **Attack scenario:** An unauthorized user (currently, anyone who can access the site) could set all thresholds to 0 (causing everything to fail) or to absurdly high values (causing everything to pass), either of which could affect clinical decisions.
- **Recommendation:** Add min/max constraints on threshold inputs and validate on both client and server side. For beam output, reasonable thresholds are typically 1-5%. Values outside expected ranges should trigger a warning or be rejected.

### [MINOR] Machine ID stored in localStorage with no validation
- **Location:** `mpc-plus/app/results/page.tsx`, lines 201-209; `mpc-plus/hooks/useResultDetailData.ts`, lines 22-28; `mpc-plus/app/page.tsx`, line 29
- **Issue:** The selected machine ID is persisted in `localStorage.getItem('selectedMachineId')` and `sessionStorage.getItem('resultDetailMachineId')` and used directly in API queries without validation against the known list of machines. If the value is tampered with, it could be passed as a query parameter to the API.
- **Attack scenario:** An attacker could set `localStorage['selectedMachineId']` to a crafted string containing special characters or another machine's ID to access data they should not see (if per-machine authorization is ever implemented). Currently there is no per-machine authorization, so the impact is low, but this could become a horizontal privilege escalation vector.
- **Recommendation:** Validate that the machine ID from localStorage matches a machine returned by `fetchMachines()` before using it in API calls. The results page (line 201-205) already does this partially by falling back to `machinesData[0]`, but the result-detail page reads it directly without validation.

### [MINOR] Path field in Beam/GeoCheck models exposes filesystem information
- **Location:** `mpc-plus/models/Beam.ts`, line 6 (`path?: string`); `mpc-plus/models/GeoCheck.ts`, line 7 (`path?: string`); `mpc-plus/api.yaml`, lines 826-827, 968-969
- **Issue:** Both Beam and GeoCheck models include a `path` field that, according to the API specification, contains "File path to beam data" or "File path to the geometry check data." These are iDrive/filesystem paths from the Varian TrueBeam system. While the frontend does not appear to directly use these paths for file access operations (no `fs` usage, no file downloads via path), the paths are included in API responses and stored in the browser. This exposes internal filesystem structure to any user who inspects the API responses.
- **Attack scenario:** The path values (e.g., `\\idrive\TrueBeam\MPC\2026-01-15\beam_6x.dat`) reveal the network file system structure, UNC paths, and naming conventions of the clinical data storage. An attacker on the hospital network could use this information to directly access the raw data files, potentially modifying them before they are ingested by the MPC system. This is an information disclosure issue that aids reconnaissance.
- **Recommendation:** The backend should not expose raw filesystem paths to the frontend unless they are needed for a specific feature (e.g., linking back to the source file). If the paths are needed, the backend should return opaque references (e.g., hashed or tokenized identifiers) instead of raw filesystem paths.

### [MINOR] Console.log statements expose debug information in production
- **Location:** `mpc-plus/app/settings/page.tsx`, lines 311, 313, 344, 352, 376, 380; `mpc-plus/components/settings/DocFactorSettings.tsx`, lines 120, 134, 138; `mpc-plus/lib/api.ts`, lines 73, 123, 233, 265, 338, etc.
- **Issue:** Numerous `console.log()` and `console.error()` statements throughout the codebase output operational details to the browser console, including threshold values, beam check data, API error messages with full stack traces, and machine IDs. In a production medical application, this is information leakage.
- **Attack scenario:** An attacker with browser console access can observe all API interactions, data structures, and error messages, which aids in crafting targeted API attacks or understanding the system architecture.
- **Recommendation:** Remove or conditionally gate all `console.log()` statements behind a development-mode check. Use a logging utility that can be configured to disable console output in production builds (e.g., `if (process.env.NODE_ENV === 'development') console.log(...)`).

### [MINOR] Report download filename constructed from user-controlled machineId
- **Location:** `mpc-plus/app/result-detail/page.tsx`, lines 356-357; `mpc-plus/app/results/page.tsx`, line 174
- **Issue:** The report download filename is constructed using `machineId` and `selectedMachine.name` which originate from API data. On line 174 of `results/page.tsx`, `selectedMachine.name.replace(/\s+/g, '_')` sanitizes spaces but not other special characters. The filename is used in `a.download = ...` which is generally safe, but unusual characters in machine names could cause unexpected behavior.
- **Attack scenario:** If a machine name contains characters like `../` or other path-sensitive sequences, the download filename could potentially be misleading or cause issues on certain operating systems. The practical risk is very low.
- **Recommendation:** Sanitize the filename more thoroughly by allowing only alphanumeric characters, hyphens, and underscores.

### [POSITIVE] .gitignore properly excludes .env files
- **Location:** `mpc-plus/.gitignore`, lines 33-34, 142-143
- **Issue:** The `.gitignore` file correctly excludes `.env*` files at both the Next.js level (line 34) and the general project level (lines 142-143). No `.env` files were found in the repository, and git history does not show any previously committed `.env` files. The Supabase key variable is named `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, correctly signaling that this is intended to be a public/anon key.
- **Recommendation:** Continue this practice. Add an `.env.example` file documenting which environment variables are needed, without actual values, to aid deployment.

### [POSITIVE] API URL construction uses URL/URLSearchParams for query parameters
- **Location:** `mpc-plus/lib/api.ts`, lines 102-106 (`fetchResults`), lines 171-179 (`fetchBeams`), lines 282-289 (`fetchGeoChecks`)
- **Issue:** The API functions use the `URL` and `URLSearchParams` APIs to construct query strings, which automatically handles URL encoding and prevents injection via query parameters. This is good practice.
- **Recommendation:** Continue using `URLSearchParams` for all query parameter construction. The DOC factor endpoints (lines 472-473, 504-505, 620) also use `encodeURIComponent()` for inline URL construction, which is acceptable but less consistent.

### [POSITIVE] No server-side rendering of user input without sanitization
- **Location:** Throughout `mpc-plus/app/` and `mpc-plus/components/`
- **Issue:** The application uses React's JSX rendering which automatically escapes strings, preventing reflected XSS. There are no instances of `dangerouslySetInnerHTML` being used with user-controlled content (the one instance in `layout.tsx` uses a static string literal). API response data is rendered via standard JSX expressions.
- **Recommendation:** Maintain this practice. If any future feature requires rendering HTML content, use a sanitization library like DOMPurify.
