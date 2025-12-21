# PhoneInfoga Copilot Instructions

## Project Overview
**PhoneInfoga** is a phone number information gathering tool with three scanning approaches:
1. **Local Scan**: Validates & parses phone numbers using `phonenumbers` library (carrier, location, timezone)
2. **Numverify Scan**: Validates via Numverify.com API (extracts hidden API key from page HTML)
3. **OVH Scan**: Checks OVH phone database for VoIP number ranges
4. **OSINT Scan** (optional): Web-based reconnaissance using Google dorks + static JSON config files

Single-file Python script with no external modules—all functionality in `phoneinfoga.py`.

## Architecture Pattern: Global State + Functional Pipelines
The tool uses **module-level global variables** to share phone number state across functions:
- `number`, `localNumber`, `internationalNumber`, `numberCountryCode`, `numberCountry` (set by `localScan()`)
- `customFormatting` (set interactively during OSINT)
- `googleAbuseToken` (accumulated if Google captcha needed)

**Key insight**: Functions rely on these globals being pre-populated. For example, `numverifyScan()` uses global `number` set by `localScan()`. This tight coupling is intentional—preserve this pattern when adding features.

## Data Flow: Scan Execution Order
1. **Parse CLI args** → extract number (single/batch) + scanner mode + output file
2. **Call `scanNumber()`** for each number:
   - `localScan(InputNumber)` → populates globals if valid
   - `numverifyScan()` → optional, respects `args.scanner` filter
   - `ovhScan()` → optional, uses `numberCountry` from globals
   - `osintScan()` → optional (interactive, skipped if `--output` used)
3. **Output**: Colored terminal OR plaintext file (OSINT unavailable in file mode)

## Output Formatting Conventions
Two color code schemes based on `args.output`:
- **Console**: Colorama `Fore`/`Style` + code prefixes (`[*]`, `[+]`, `[!]`, `(!)`)
- **File**: Plain text prefixes only (`[*]`, `[+]`, `[!]`, `(!)`)

When modifying output, preserve both schemes and ensure the condition check occurs early (see lines ~530-540).

## Critical Dependencies & Integration Points
- **`phonenumbers` library**: Parses/formats numbers in E164 format; provides carrier/timezone lookups
- **`restcountries.eu` API**: Maps dial codes to country codes (called in `localScan()`)
- **OSINT JSON files**: `osint/{individuals,reputation,social_medias,disposable_num_providers}.json` define Google dorks with `$n`, `$i`, `$l` placeholder substitution (see `replaceVariables()`)
- **Google Search**: Scrapes results; handles 503 captcha challenges via `googleAbuseToken` accumulation

## Common Modification Points
- **Adding a new scanner**: Create function `newScannerScan()`, add to `scanners` list, call from `scanNumber()`
- **Changing output format**: Update code prefix assignments (lines ~525-540) for both modes
- **OSINT template expansion**: Add JSON file + dork loading function (pattern: `osintScan()` → individual/reputation/social/disposable)
- **Number parsing logic**: Modify `localScan()` or `formatNumber()` carefully—affects all downstream globals

## Testing & Validation
- Input: Single number (`-n`) or file batch (`-i`). Output: Console or file (`-o`)
- **Validation**: E164 format required; script exits if `phonenumbers.is_valid_number()` fails
- **Edge case**: OSINT mode explicitly forbidden with `--output` (terminates immediately)
- **Google captcha**: User must interactively provide `GOOGLE_ABUSE_EXEMPTION` cookie if 503 triggered

## Code Style Notes
- PEP8-ish but loose: functions use PascalCase for inputs (`InputNumber`), snake_case globals
- Bare `except` clauses throughout (catches import errors, network timeouts)—preserve for robustness in production CLI
- User interaction via `input()` in OSINT functions—replace with automation/mocking in non-interactive modes
