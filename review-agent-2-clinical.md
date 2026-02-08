# Agent 2: Clinical Domain Correctness Review

## Summary

This review identifies **three critical findings** and several important issues in the clinical data handling pipeline. The most severe are: (1) a `toCamelCase` key-conversion function that silently destroys geometry metric status dictionary keys, causing all geometry pass/fail statuses to default to PASS regardless of the backend's determination; (2) a pervasive fail-open pattern where missing or malformed status fields silently default to PASS across the entire application; and (3) the absence of division-by-zero guards and range validation in the DOC factor calculation, which converts MPC relative output to absolute dose. Additionally, a naming mismatch between metric names and the `formatMetricValue` function means percentage units are never displayed alongside beam output and uniformity values.

---

## Calculation Analysis

### CALCULATION: DOC Factor Computation

```
CALCULATION: DOC Factor = msdAbs / mpcRel
LOCATION: mpc-plus/components/settings/DocFactorSettings.tsx, lines 52-53
IMPLEMENTATION:
  1. User selects a beam check from a specific date. The beam check has a `relOutput` value (MPC relative output).
  2. User enters `msdAbs` — the measured absolute output from an independent dosimetry system (e.g., ion chamber).
  3. Frontend computes preview: `calculatedDocFactor = parseFloat(msdAbs) / selectedBeamCheck.relOutput`
  4. On save, `msdAbs` and `mpcRel` (= selectedBeamCheck.relOutput) are sent to the backend.
  5. The backend computes `docFactorValue = msdAbs / mpcRel` server-side.
  6. The `docFactorValue` is omitted from the create payload type (Omit<DocFactor, 'id' | 'docFactorValue' | ...>),
     confirming the backend is the source of truth for the stored factor.
EXPECTED METHOD:
  DOC = AbsoluteOutput_measured / RelativeOutput_MPC_at_calibration
  This is a standard cross-calibration ratio approach. When applied later:
    AbsoluteOutput_current = RelativeOutput_MPC_current * DOC
    = RelativeOutput_MPC_current * (AbsoluteOutput_measured / RelativeOutput_MPC_at_calibration)
    = AbsoluteOutput_measured * (RelativeOutput_MPC_current / RelativeOutput_MPC_at_calibration)
  This correctly scales the original absolute measurement by the ratio of current-to-calibration MPC readings.
MATCH: Yes — the formula is mathematically correct for a single-point cross-calibration scaling.
CLINICAL IMPACT IF WRONG: HIGH — An incorrect DOC factor would cause all subsequent absolute dose
  calculations to be systematically wrong, potentially masking output drift that affects patient treatments.
```

### CALCULATION: Absolute Output Application

```
CALCULATION: absOutput = relOutput * docFactor.docFactorValue
LOCATION: mpc-plus/lib/transformers/resultTransformers.ts, lines 85-87
IMPLEMENTATION:
  1. For each beam, find the applicable DOC factor by matching beam type name/ID.
  2. If DOC factor exists and has a non-falsy docFactorValue:
     absOutput = beam.relOutput * docFactor.docFactorValue
  3. Result formatted to 4 decimal places and stored as `absoluteValue` on the metric.
EXPECTED METHOD:
  absOutput = relOutput_current * (msdAbs / mpcRel_calibration)
  = relOutput_current * DOC
  This is correct.
MATCH: Yes
CLINICAL IMPACT IF WRONG: HIGH — Wrong absolute output would misrepresent machine dose calibration status.
```

### CALCULATION: Baseline Subtraction for Trend Graphs

```
CALCULATION: displayValue = rawValue - baselineValue
LOCATION: mpc-plus/components/results/GraphSection.tsx, lines 120-133
IMPLEMENTATION:
  1. For each selected metric, determine baseline value:
     - Date mode: find data point matching baseline date, extract the metric's value.
     - Manual mode: use manually entered values for output, uniformity, center shift (others default to 0).
  2. For each graph data point: nextPoint[key] = Number((rawValue - baselineValue).toFixed(3))
  3. If baseline exists, a reference line at y=0 is drawn.
EXPECTED METHOD:
  Delta = current_value - baseline_value is the standard approach for showing change relative to baseline.
  This is consistent with how MPC baseline comparisons work.
MATCH: Yes
CLINICAL IMPACT IF WRONG: MEDIUM — Incorrect baseline subtraction could hide or exaggerate trends.
  The current implementation is mathematically correct.
```

### CALCULATION: Graph Y-Axis Domain Selection

```
CALCULATION: Y-axis range selection based on metric type
LOCATION: mpc-plus/lib/services/graphService.ts, lines 11-27 and
          mpc-plus/components/results/GraphSection.tsx, lines 136-174
IMPLEMENTATION:
  1. getDefaultDomainForMetric checks metric name (lowercased) for substrings:
     - "output change" -> [-6, 6]
     - "uniformity change" -> [-5, 5]
     - "center shift" -> [-4, 4]
     - Default -> [-6, 6]
  2. Actual metric names are "Relative Output (6x)", "Relative Uniformity (6x)", "Center Shift (6x)".
  3. "relative output (6x)".includes("output change") = FALSE
  4. "relative uniformity (6x)".includes("uniformity change") = FALSE
  5. "center shift (6x)".includes("center shift") = TRUE
  6. Result: Output and uniformity both get DEFAULT [-6, 6], center shift gets [-4, 4].
EXPECTED METHOD:
  Output should get [-6, 6] (gets it by accident via default).
  Uniformity should get [-5, 5] (gets [-6, 6] instead — slightly wider).
  Center shift should get [-4, 4] (correctly applied).
MATCH: Partial — Output works by coincidence (both intended and default are [-6,6]).
  Uniformity gets a wider range than intended. Center shift is correct.
CLINICAL IMPACT IF WRONG: LOW — Wider Y-axis makes small changes harder to see visually, but values
  are still numerically correct. The graph auto-expands to fit data anyway (lines 152-163).
```

### CALCULATION: Graph Threshold Shading

```
CALCULATION: Threshold shading bands on graphs
LOCATION: mpc-plus/components/results/GraphSection.tsx, lines 177-194
IMPLEMENTATION:
  1. Takes the Y-axis domain [min, max] and computes range = max - min.
  2. topThreshold = max - (range * topPercent / 100)
  3. bottomThreshold = min + (range * bottomPercent / 100)
  4. Shades the areas [topThreshold, max] and [min, bottomThreshold] as warning regions.
  Default percentages are 16.67% each.
EXPECTED METHOD:
  This is a cosmetic UI feature showing "warning bands" on the edges of the Y-axis range.
  It is NOT tied to clinical thresholds — it's a configurable visual indicator.
  The actual pass/fail determination is done by the backend.
MATCH: Cannot verify clinical relevance — these are purely visual aid settings, not clinical thresholds.
CLINICAL IMPACT IF WRONG: LOW — This only affects visual presentation. The default 16.67% is arbitrary
  and not connected to any clinical tolerance. The user can configure it in settings.
```

### CALCULATION: Geometry Metric absoluteValue Field

```
CALCULATION: absoluteValue = Math.abs(def.value)
LOCATION: mpc-plus/lib/transformers/resultTransformers.ts, line 155
IMPLEMENTATION:
  For each geometry metric, absoluteValue is set to the mathematical absolute value of the metric
  (removing the sign), formatted to 3 decimal places.
EXPECTED METHOD:
  This field name is confusing — for beam checks, "absoluteValue" means DOC-corrected absolute dose.
  For geometry checks, it means the unsigned magnitude. These are two different concepts sharing one field.
  The computation itself (Math.abs) is valid if the intent is to show unsigned deviation magnitude.
MATCH: Partial — Correct computation but semantically overloaded field name.
CLINICAL IMPACT IF WRONG: LOW — The original signed value is still available in the `value` field.
  The absoluteValue column is supplementary. However, the dual meaning could confuse users.
```

---

## Findings

### CRITICAL-1: toCamelCase Destroys Geometry MetricStatuses Dictionary Keys — All Geometry Statuses Silently Default to PASS

- **Location:** `mpc-plus/lib/api.ts`, lines 14-34 (toCamelCase function); `mpc-plus/lib/transformers/resultTransformers.ts`, lines 131-314 (mapGeoCheckToResults)
- **Issue:** The `toCamelCase` function recursively converts ALL object keys in the API response, including the keys inside the `metricStatuses` dictionary (a `Record<string, string>`). The function converts both snake_case and PascalCase to camelCase:

  - If backend sends PascalCase: `"IsoCenterSize"` becomes `"isoCenterSize"`
  - If backend sends snake_case: `"iso_center_size"` becomes `"isoCenterSize"`
  - If backend sends camelCase: `"isoCenterSize"` stays `"isoCenterSize"`

  But `mapGeoCheckToResults` looks up statuses using PascalCase keys:
  ```typescript
  // Line 172: key is 'IsoCenterSize'
  { name: 'Iso Center Size', value: gc.isoCenterSize, key: 'IsoCenterSize' },
  ```

  After `toCamelCase` conversion, the actual key in `metricStatuses` would be `"isoCenterSize"` (camelCase), but the lookup searches for `"IsoCenterSize"` (PascalCase). The lookup returns `undefined`, and the fallback at line 145 produces `'PASS'`:
  ```typescript
  const backendStatus = metricStatuses[def.key] || 'PASS';
  ```

  Similarly, the MLC leaf status key `'mlc_leaf_position'` (line 216) would be converted to `'mlcLeafPosition'` by toCamelCase, so the lookup `metricStatuses['mlc_leaf_position']` also returns `undefined`, defaulting to `'PASS'`.

  The same issue affects `'mlc_backlash'` keys on lines 269 and 284.

  **Every geometry status from the backend is silently discarded. All geometry metrics display as PASS regardless of actual status.**

- **Clinical Impact:** CRITICAL. A linear accelerator could have failing geometry checks (e.g., isocenter drift, MLC leaf position errors, gantry offset) and the application would display everything as PASS. Users would not be alerted to geometry issues that could directly affect treatment accuracy. Isocenter size, MLC positioning, and jaw accuracy are fundamental to safe radiation delivery.

- **Verification caveat:** This analysis assumes the backend returns `metricStatuses` as a JSON object (not a pre-serialized string). If the backend sends a string-serialized JSON that is later parsed separately (bypassing toCamelCase), this issue would not apply. However, the TypeScript model defines it as `Record<string, string>` and there is no separate parsing step in the code.

- **Recommendation:** The `toCamelCase` function must not convert keys inside data dictionaries like `metricStatuses`. Two approaches:
  1. Exclude known dictionary fields from recursive conversion
  2. Normalize the lookup keys in `mapGeoCheckToResults` to match whatever casing `toCamelCase` produces

  Example fix for option 2 — normalize the lookup keys:
  ```typescript
  // In mapGeoCheckToResults, convert key to match toCamelCase output:
  const normalizeKey = (key: string): string => {
      // Convert PascalCase to camelCase to match toCamelCase output
      return key.charAt(0).toLowerCase() + key.slice(1);
  };

  // Then use: metricStatuses[normalizeKey(def.key)] || 'PASS'
  ```

  However, this only works if the backend sends PascalCase. The most robust fix is to stop applying toCamelCase to metricStatuses entirely, or to use a well-defined status key contract between frontend and backend.

---

### CRITICAL-2: Pervasive Fail-Open Pattern — Missing Status Fields Default to PASS

- **Location:** Multiple locations:
  - `mpc-plus/lib/transformers/resultTransformers.ts`, line 79: `beam.relOutputStatus || 'pass'`
  - `mpc-plus/lib/transformers/resultTransformers.ts`, line 94: `beam.relUniformityStatus || 'pass'`
  - `mpc-plus/lib/transformers/resultTransformers.ts`, line 101: `beam.centerShiftStatus || 'pass'`
  - `mpc-plus/lib/transformers/resultTransformers.ts`, line 111: `beam.status || 'PASS'`
  - `mpc-plus/lib/transformers/resultTransformers.ts`, line 145: `metricStatuses[def.key] || 'PASS'`

- **Issue:** Every status field in the application uses a logical OR with `'pass'` or `'PASS'` as the fallback. This means:
  - If the backend omits a status field (bug, schema change, network issue truncating response), the UI shows PASS.
  - If `toCamelCase` renames a status field (e.g., `rel_output_status` becomes `relOutputStatus` but the code accesses `relOutputStatus` — this one actually works correctly), any mismatch defaults to PASS.
  - A `null` or empty string status also defaults to PASS.

  In clinical quality assurance software, the safe default should be UNKNOWN or FAIL, not PASS. A fail-open design means that system errors are invisible to the user and could mask genuine machine performance problems.

- **Clinical Impact:** CRITICAL. If the backend has a bug, a schema change, or a data corruption issue that drops status fields, every check in the application would silently show as PASS. Users would have no indication that the status determination failed. In radiation therapy QA, false PASS results could allow a malfunctioning machine to continue treating patients.

- **Recommendation:** Change the default status to `'unknown'` or `'warning'` and render it distinctly in the UI (e.g., gray or yellow badge). Example:
  ```typescript
  const status = (beam.relOutputStatus || 'unknown').toLowerCase();
  ```
  The UI should render 'unknown' status with a clear visual indicator (e.g., a question mark icon or gray badge) so users know the status was not determined by the backend.

---

### CRITICAL-3: DOC Factor Division-by-Zero and Missing Range Validation

- **Location:** `mpc-plus/components/settings/DocFactorSettings.tsx`, lines 52-53 (frontend preview); `mpc-plus/lib/api.ts`, line 641 (Supabase fallback defaults null relOutput to 0)
- **Issue:**

  1. **Division by zero:** The DOC factor formula is `msdAbs / relOutput`. There is no guard against `relOutput` being 0. In the Supabase fallback path at `api.ts` line 641:
     ```typescript
     relOutput: b.rel_output ?? 0,
     ```
     If the database has a NULL `rel_output`, it defaults to 0. If a user selects this beam check for DOC factor creation, the preview shows `msdAbs / 0 = Infinity`, and the backend would receive `mpcRel: 0`, potentially computing or storing an infinite DOC factor.

  2. **No range validation:** The `msdAbs` input field has no minimum, maximum, or sanity checks. A user entering `10000` instead of `1.0000` (off by 4 orders of magnitude due to a typo) would produce a DOC factor 10,000x too large. All subsequent absolute output calculations would be off by this factor.

  3. **No confirmation of computed factor:** The preview shows the computed DOC factor, but there is no warning if the value is outside a reasonable range. Typical DOC factors should be close to 1.0 (within maybe 0.8 to 1.2 for realistic scenarios). A value of 100 or 0.001 almost certainly indicates an error.

- **Clinical Impact:** CRITICAL. An incorrect DOC factor would systematically scale all absolute output values for a given beam type. If the factor is wildly wrong (e.g., Infinity, 0, or orders of magnitude off), every absolute output reading for that energy would be meaningless. Since DOC factors are used to convert MPC relative readings to absolute dose, a wrong factor could make a 5% output drift appear as normal, or a stable machine appear to have dangerous drift.

- **Recommendation:**
  1. Add a division-by-zero guard:
     ```typescript
     const calculatedDocFactor = selectedBeamCheck && msdAbs && selectedBeamCheck.relOutput !== 0
         ? parseFloat(msdAbs) / selectedBeamCheck.relOutput
         : null;
     ```
  2. Add range validation with a warning:
     ```typescript
     const isReasonableDocFactor = calculatedDocFactor !== null
         && calculatedDocFactor > 0.5 && calculatedDocFactor < 2.0;
     // Show warning if outside range but still allow save with confirmation
     ```
  3. Do NOT default null `rel_output` to 0 in the Supabase fallback. Either skip the record or show an error:
     ```typescript
     relOutput: b.rel_output ?? null, // Then filter out entries with null relOutput
     ```

---

### IMPORTANT-1: Metric Name Mismatch Causes Missing Percentage Units in Display

- **Location:** `mpc-plus/lib/transformers/resultTransformers.ts`, lines 9-21 (formatMetricValue); lines 75, 93, 100 (metric name creation)
- **Issue:** The `formatMetricValue` function applies the `%` suffix only when the metric name contains `"output change"` or `"uniformity change"` (lines 14-16). However, the actual metric names created by `createBeamSpecificMetricName` are:
  - `"Relative Output (6x)"` — does NOT contain "output change"
  - `"Relative Uniformity (6x)"` — does NOT contain "uniformity change"
  - `"Center Shift (6x)"` — contains "center shift" (matches line 17, but has no unit suffix in the format function either)

  As a result, the percentage-suffix code on lines 14-16 is effectively dead code. Beam output and uniformity values are displayed as bare numbers (e.g., `"1.002"`) without the `%` unit.

  Additionally, Center Shift is displayed without any unit (mm is expected per the settings page definition `'Center Shift': 'Center Shift (mm)'`).

  The settings page at `mpc-plus/app/settings/page.tsx` lines 44-48 defines the units:
  ```typescript
  const BEAM_METRICS = {
    'Relative Output': 'Relative Output (%)',
    'Relative Uniformity': 'Relative Uniformity (%)',
    'Center Shift': 'Center Shift (mm)',
  };
  ```
  But these units only appear on the settings page, not in the results display.

- **Clinical Impact:** IMPORTANT. Without visible units, users must remember whether a value like `1.002` is a percentage (1.002%), a ratio, or something else. Misinterpreting units by a factor of 100 (e.g., thinking 1% is 100%) could lead to incorrect clinical decisions. While experienced physicists may know the convention, any QA software should display units unambiguously.

- **Recommendation:** Update the `formatMetricValue` conditions to match actual metric names:
  ```typescript
  if (lower.includes('output') || lower.includes('uniformity')) {
      return `${num.toFixed(2)}%`;
  }
  if (lower.includes('center shift')) {
      return `${num.toFixed(3)} mm`;
  }
  ```
  Alternatively, store the unit alongside the metric definition and pass it through to the display layer.

---

### IMPORTANT-2: MLC Leaf Group Status Logic Has Operator Precedence Bug

- **Location:** `mpc-plus/lib/transformers/resultTransformers.ts`, lines 233-238, 249-254, 274-279, 290-295
- **Issue:** The MLC Leaves A group status is determined by:
  ```typescript
  status: (gc.mlcLeavesA && metricStatuses['mlc_leaf_position']) === 'FAIL' ? 'FAIL' : 'PASS',
  ```
  This expression relies on JavaScript short-circuit evaluation:
  1. If `gc.mlcLeavesA` is truthy (a non-null object), the expression evaluates to `metricStatuses['mlc_leaf_position']`.
  2. Then checks if that result `=== 'FAIL'`.

  However, due to the CRITICAL-1 toCamelCase issue, `metricStatuses['mlc_leaf_position']` is always `undefined` (the key was converted to `'mlcLeafPosition'`). So `undefined === 'FAIL'` is always `false`, and the group status is always `'PASS'`.

  Even without the toCamelCase issue, this expression is fragile. The `&&` short-circuits: if `gc.mlcLeavesA` is falsy, the entire left side is falsy, `falsy === 'FAIL'` is false, and status is 'PASS'. This is correct behavior (no data = no failure) but the intent is unclear and could confuse future developers.

  The same pattern appears for `gc.mlcLeavesB` (line 249-254), `gc.mlcBacklashA` (line 274-279), and `gc.mlcBacklashB` (line 290-295).

- **Clinical Impact:** IMPORTANT (compounded by CRITICAL-1). MLC leaf group pass/fail status is never correctly determined from backend data. MLC positioning accuracy is critical for IMRT and VMAT treatments where leaf positions define the dose distribution. A failing MLC would be reported as PASS.

- **Recommendation:** After fixing the toCamelCase key issue (CRITICAL-1), simplify the expression:
  ```typescript
  const mlcLeafStatus = metricStatuses[normalizedMlcKey] || 'PASS';
  // ...
  status: mlcLeafStatus.toUpperCase() === 'FAIL' ? 'FAIL' : 'PASS',
  ```

---

### IMPORTANT-3: Individual MLC Leaf Status Always Shows PASS

- **Location:** `mpc-plus/lib/transformers/resultTransformers.ts`, lines 219-232 (MLC Leaves A), lines 241-248 (MLC Leaves B), lines 266-279 (Backlash A), lines 283-295 (Backlash B)
- **Issue:** Individual MLC leaf metrics are always created with `status: 'pass'` hardcoded (line 230):
  ```typescript
  mlcAMetrics.push({ name: `MLC A Leaf ${key}`, value: val as number, thresholds: thresholdVal, absoluteValue: '', status: 'pass' });
  ```
  The code comments (lines 199-226) acknowledge this is a known limitation: the backend uses a single key `"mlc_leaf_position"` for all leaves and overwrites it, so the frontend cannot determine which specific leaf failed.

  This means even if a specific leaf is out of tolerance, the individual leaf row in the UI shows a green PASS indicator. Only the group-level status could reflect a failure (but it also fails due to CRITICAL-1).

- **Clinical Impact:** IMPORTANT. Users cannot identify which specific MLC leaf is out of tolerance. For MLC troubleshooting, knowing which leaf(s) failed is essential for maintenance. The user must go to the original Varian MPC report to identify the failing leaf.

- **Recommendation:** This is acknowledged as a backend limitation. The backend should be updated to provide per-leaf status keys (e.g., `"mlc_leaf_position_11"`, `"mlc_leaf_position_12"`, etc.). As a frontend workaround, the UI could perform local threshold comparison if the threshold value is available:
  ```typescript
  const localStatus = threshold && Math.abs(val as number) > threshold.value ? 'fail' : 'pass';
  ```
  However, this duplicates backend logic and could diverge. The preferred fix is a backend change.

---

### IMPORTANT-4: Units Not Documented in DOC Factor Workflow

- **Location:** `mpc-plus/components/settings/DocFactorSettings.tsx`, lines 446-457
- **Issue:** The DOC factor creation form asks for "Measured Absolute Output (Msd Abs)" with a numeric input, but:
  - No unit is specified (cGy? Gy? cGy/MU? Ratio?)
  - No calibration conditions are documented (SSD? field size? depth?)
  - No helper text explains what value to enter
  - The step size is `0.0001`, which suggests a value near 1.0 (ratio), but this is not explicit

  The MPC relative output is also shown without units: `Rel: {check.relOutput.toFixed(4)}` (line 436).

  Without clear unit documentation, a user could enter a value in the wrong units. For example, if the convention is cGy/MU and they enter Gy/MU, the DOC factor would be off by a factor of 100.

- **Clinical Impact:** IMPORTANT. Dose output is the single most critical parameter in radiation therapy. If a user enters the wrong units for `msdAbs`, every subsequent absolute output calculation for that beam type would be wrong by a multiplicative factor. The application should make the expected units unambiguous.

- **Recommendation:** Add explicit unit labels and helper text:
  ```typescript
  <Label>Measured Absolute Output (cGy/MU at reference conditions)</Label>
  // ...
  <p className="text-xs text-gray-500 mt-1">
      Enter the ion chamber reading in cGy/MU at 100 cm SSD, 10x10 cm field, dmax depth.
      Typical values: 0.95 to 1.05.
  </p>
  ```
  The exact conditions should be institution-configurable or documented in the application's user guide. Without backend documentation, I cannot verify what units the system expects.

---

### IMPORTANT-5: Multiple Beam Checks Per Day Overwrite Each Other in Graph Data

- **Location:** `mpc-plus/lib/services/graphService.ts`, lines 104-121
- **Issue:** When aggregating beam data for graphs, the code iterates through all beams for a given day:
  ```typescript
  const dayBeams = beams.filter(b => b.date && b.date.startsWith(isoDate));
  dayBeams.forEach(b => {
      if (b.type) {
          const key = getMetricKey(createBeamSpecificMetricName('Relative Output', type));
          dataPoint[key] = b.relOutput;  // OVERWRITES previous value
      }
  });
  ```
  If there are multiple beam checks of the same type on the same day (which is common — MPC can be run multiple times), each subsequent check overwrites the previous one. The graph shows only the LAST check of the day, silently discarding earlier checks.

  The user may be looking at an intra-day trend where the first morning check showed a problem and a repeat check in the afternoon was better. The graph would only show the afternoon result, potentially hiding the morning anomaly.

- **Clinical Impact:** IMPORTANT. Silent data loss in trend graphs could hide transient machine issues. If a physicist reviews the graph and sees a smooth trend, they would not know that an earlier same-day check had an anomalous result.

- **Recommendation:** Options:
  1. Average the values for the same day (simple, but loses information)
  2. Show multiple data points per day (preferred, but requires graph design changes)
  3. Use timestamps instead of dates as the X-axis when zoomed in
  4. At minimum, show a tooltip indicating how many checks occurred on each day

---

### IMPORTANT-6: Geometry Threshold Display Uses Symmetric Format for Non-Symmetric Metrics

- **Location:** `mpc-plus/lib/transformers/resultTransformers.ts`, line 148
- **Issue:** All geometry metric thresholds are displayed with `+- ${threshold.value.toFixed(2)}`:
  ```typescript
  const thresholdVal = threshold ? `+- ${threshold.value.toFixed(2)}` : '';
  ```
  However, some geometry metrics are inherently non-negative:
  - **Iso Center Size** (diameter) is always >= 0. Showing "+- 1.00" implies the value could be -1.00, which is physically meaningless for a size measurement.
  - **Max Position Error** is typically an unsigned magnitude.
  - **Rotation Induced Shift** may be unsigned.

  Meanwhile, metrics like jaw positions and couch offsets are signed and symmetric thresholds make sense.

  The Settings page also uses a single "Tolerance" value for all geometry metrics, applied uniformly as symmetric thresholds.

- **Clinical Impact:** MINOR to IMPORTANT. Displaying "+- 1.00" for a size measurement is misleading but does not cause incorrect pass/fail determination (that is done by the backend). It could confuse users about what tolerance is actually being applied.

- **Recommendation:** For non-negative metrics like Iso Center Size and Max Position Error, use a one-sided threshold display:
  ```typescript
  const thresholdVal = threshold ? `<= ${threshold.value.toFixed(2)}` : '';
  ```
  This requires the frontend to know which metrics are non-negative, either through metadata from the backend or a local mapping.

---

### MINOR-1: formatMetricValue Does Not Handle NaN from Empty String Multiplication

- **Location:** `mpc-plus/lib/transformers/resultTransformers.ts`, lines 9-21
- **Issue:** The function signature accepts `value: string | number`. It converts to `Number(value)` and checks `Number.isNaN(num)`. However, the CheckMetric type also allows `value` to be an empty string `''`:
  - `Number('')` is `0`, not NaN. So an empty-string value would display as `"0.000"` instead of `"-"`.
  - The check `value === ''` on line 10 catches this case and returns `'-'`.
  - So this is actually handled correctly. No issue.

  However, the function does NOT check for `Infinity` or `-Infinity`, which could result from the division-by-zero issue in DOC factor calculations:
  - `Number(Infinity)` is `Infinity`.
  - `Infinity.toFixed(3)` returns `"Infinity"` in most JS engines — this would display in the UI as the text "Infinity".

- **Clinical Impact:** MINOR. If a DOC factor of Infinity is somehow stored and applied, the absolute value column would show "Infinity", which while obviously wrong, would be visible to the user (unlike a silent PASS default). Still, the input validation should prevent this upstream.

- **Recommendation:** Add an Infinity check:
  ```typescript
  if (!Number.isFinite(num)) return 'ERR';
  ```

---

### MINOR-2: Supabase Fallback Path Does Not Apply toCamelCase Consistently

- **Location:** `mpc-plus/lib/api.ts`, multiple functions
- **Issue:** Inconsistent `toCamelCase` application across API functions:
  - `fetchBeams` (line 181): calls `toCamelCase(data)` for REST
  - `fetchGeoChecks` (line 291): calls `toCamelCase(data)` for REST
  - `fetchDocFactors` (line 475): does NOT call `toCamelCase` for REST
  - `fetchMachines` (line 63): does NOT call `toCamelCase` for REST
  - `fetchThresholds` (line 326): calls `toCamelCase` for REST AND Supabase
  - `fetchGeoChecks` Supabase path (line 302): does NOT call `toCamelCase`

  For `fetchDocFactors`, if the backend returns PascalCase field names (as the API spec suggests), properties like `docFactorValue` would be `undefined` because the actual key would be `DocFactorValue`. The check at line 85 in resultTransformers.ts (`if (docFactor && docFactor.docFactorValue)`) would fail silently, and no absolute output would be calculated.

- **Clinical Impact:** MINOR to IMPORTANT depending on actual backend response format. If DOC factors are not properly deserialized, absolute output values would silently not be shown (no error, just a blank column).

- **Recommendation:** Apply `toCamelCase` consistently to all REST API responses, or ensure all backend endpoints return camelCase.

---

### MINOR-3: Duplicate Query Parameter Setting in fetchBeams and fetchGeoChecks

- **Location:** `mpc-plus/lib/api.ts`, lines 177-179 (fetchBeams) and lines 286-289 (fetchGeoChecks)
- **Issue:** `startDate` and `endDate` query parameters are set twice:
  ```typescript
  if (params.startDate) url.searchParams.set('startDate', params.startDate);
  if (params.endDate) url.searchParams.set('endDate', params.endDate);
  if (params.startDate) url.searchParams.set('startDate', params.startDate);  // Duplicate
  if (params.endDate) url.searchParams.set('endDate', params.endDate);       // Duplicate
  ```
  Since `.set()` overwrites the previous value, this is functionally harmless but indicates copy-paste error.

- **Clinical Impact:** None. Functionally harmless.
- **Recommendation:** Remove the duplicate lines.

---

### POSITIVE-1: Backend Is the Source of Truth for Pass/Fail

- **Location:** `mpc-plus/lib/transformers/resultTransformers.ts`, lines 76-104
- **Detail:** The application correctly delegates pass/fail determination to the backend. The frontend receives status fields (`beam.relOutputStatus`, `beam.relUniformityStatus`, etc.) and displays them. It does not re-implement threshold comparison logic on the frontend for beam checks. This is the correct architecture — the backend applies validated thresholds and the frontend displays the result. (The one exception is the fallback to 'pass' when status is missing, which is the CRITICAL-2 issue above.)

---

### POSITIVE-2: DOC Factor Source of Truth Is Backend

- **Location:** `mpc-plus/lib/api.ts`, line 551 (`Omit<DocFactor, 'id' | 'docFactorValue' | ...>`)
- **Detail:** The frontend computes the DOC factor for preview only. The actual stored `docFactorValue` is computed by the backend from the submitted `msdAbs` and `mpcRel`. This prevents frontend rounding or precision issues from affecting the stored factor.

---

### POSITIVE-3: Baseline Subtraction Math Is Correct

- **Location:** `mpc-plus/components/results/GraphSection.tsx`, lines 115-133
- **Detail:** The baseline subtraction `value - baseline` is the correct operation for showing delta from baseline. The code properly handles:
  - Missing baseline values (skips subtraction, keeps raw value)
  - NaN checks via `typeof value === 'number'`
  - Appropriate rounding with `toFixed(3)`

---

## Cannot Verify Without Backend

The following items require access to the backend source code or Varian MPC documentation to fully verify:

1. **metricStatuses key format:** The exact casing of keys in the `metricStatuses` dictionary as sent by the backend is unknown. The critical-1 finding assumes the backend sends PascalCase or snake_case keys that get converted by toCamelCase. If the backend sends keys matching the frontend's expected casing AND somehow bypasses toCamelCase, the issue would not manifest.

2. **DOC factor units and conditions:** Without knowing what units the backend stores for `msdAbs` and `mpcRel`, and what calibration conditions are assumed, it is impossible to verify that the DOC factor is applied in a physically meaningful way.

3. **Backend threshold comparison logic:** The frontend does not implement threshold comparisons (except for display). The actual pass/fail logic is in the backend. We cannot verify that the backend correctly applies symmetric vs. asymmetric thresholds, handles edge cases, or uses the correct comparison operators.

4. **Backend DOC factor computation:** The frontend sends `msdAbs` and `mpcRel` to the backend. The backend computes `docFactorValue`. We cannot verify that the backend formula matches the frontend preview (`msdAbs / mpcRel`) or that it includes validation.

5. **MPC relative output interpretation:** Whether `relOutput` values from MPC are ratios (near 1.000), percentage changes (near 0%), or absolute values depends on the backend's interpretation of Varian MPC data files. The frontend treats them as raw numbers, which is correct regardless of interpretation, but the units shown to users should match.

---

## Risk Summary

| Finding | Severity | Likelihood | Clinical Risk |
|---------|----------|------------|---------------|
| CRITICAL-1: toCamelCase destroys metricStatuses keys | Critical | Very High | All geometry statuses show PASS |
| CRITICAL-2: Fail-open defaults to PASS | Critical | High | Backend errors invisible to users |
| CRITICAL-3: DOC factor div-by-zero, no range validation | Critical | Medium | Wrong absolute dose values |
| IMPORTANT-1: Missing % units on beam metrics | Important | Confirmed | Unit misinterpretation |
| IMPORTANT-2: MLC group status operator precedence | Important | Very High (compounded by C-1) | MLC failures shown as PASS |
| IMPORTANT-3: Individual leaf status always PASS | Important | Confirmed (known limitation) | Cannot identify failing leaves |
| IMPORTANT-4: DOC factor units undocumented | Important | Medium | Wrong unit entry by user |
| IMPORTANT-5: Graph overwrites multiple daily checks | Important | Medium | Transient issues hidden |
| IMPORTANT-6: Symmetric threshold display for non-symmetric metrics | Important | Low | User confusion |
