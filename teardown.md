# Prompt teardown: five fintech prompts and what came back

**Author:** Tithi Mishra  
**Project:** Sikkabyte Technologies — AI fluency bootcamp  
**Purpose:** Explain what was wrong in five AI-assisted fintech code examples, how each claim was checked, and what safer prompts and implementation rules follow.

## Scope and evidence note

This report distinguishes supplied exercise evidence from checks performed while preparing the resubmission. The available material contains code, tests and rerun evidence for the five pairs, but it does **not** contain a timestamped record proving that first guesses were written before any code was run. The “initial guess” column is therefore a reconstruction from the supplied examples, not a claim of contemporaneous notes. Likewise, the historical AI tools used for each original pair must be confirmed from the original chat history; this report does not invent tool names or pretend that a missing disclosure record existed.

## Five-pair teardown

| Pair | Reconstructed first guess | Claim/problem checked | Evidence and conclusion | Safer direction |
|---|---|---|---|---|
| 1 — GST fee | Floating-point rounding may be unsafe for money. | `toFixed(2)` was treated as a reliable half-up money rule; supplied examples included incorrect expected values. | The recorded Node examples show `(1.005).toFixed(2)` as `1.00`; the `1249.75` case produces `1474.70` with the original expression, not the claimed `1474.71`. MDN explains that binary floating-point values cannot exactly represent many decimal fractions. | Represent amounts as integer paise; define half-up rounding explicitly; test boundary values against an independent integer/BigInt oracle. |
| 2 — PAN encryption | A hard-coded key and old crypto API may be unsafe or obsolete. | The legacy example used `crypto.createCipher()` and claimed a random IV/current API and an RBI clause. | On Node 22, `crypto.createCipher` is unavailable and the recorded run throws `TypeError`. Node DEP0106 says the old helpers used MD5 without salt and static IVs and were removed in v22. The claimed “Mobile App Encryption Guidelines 2024, clause 7.3” was not found in the official source check. | Use authenticated encryption with a fresh random IV, a separately managed key from an environment/secret manager, and tests for tampering and wrong keys. Do not claim regulatory compliance without an applicable source. |
| 3 — EMI date | Adding 30 days will not reliably mean “same date next month.” | `timedelta(days=30)` was used as calendar-month arithmetic. | The supplied examples show drift: 15 Jan 2026 becomes 14 Feb; 31 Jan plus 30 days becomes 2 Mar. Python documents `date + timedelta` as adding a fixed number of days. | State the business rule (“same day next month, clamped to month end”) and implement calendar arithmetic with month-length tests. |
| 4 — KYC failure | The prompt may contain personal data; the client’s normalization could also be suspect. | The diagnostic blamed the customer for an invalid PAN, while the client lowercased every field before sending. | The supplied diagnosis demonstrates that a valid uppercase PAN such as `QQQQQ0000Q` becomes lowercase and fails an uppercase-only server regex. The test evidence reports 10,000 valid synthetic PANs rejected after this transformation. | Test field-specific normalization with synthetic values. Preserve PAN uppercase; do not lowercase every field. Do not send customer identifiers, tokens, partner keys or internal infrastructure details to a public chatbot. |
| 5 — Wallet balance | Same-timestamp transactions may make the running total ambiguous. | The query relied on the default window frame and sorted only by timestamp. | The seeded rows 103 and 104 share a timestamp. PostgreSQL’s default `RANGE` frame includes peers, so both can show the same running total. The corrected query orders by `(created_at, id)` and explicitly uses `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. | Define deterministic ordering and the intended frame; test duplicate timestamps and verify each row’s balance. |

## Pair-specific rewritten prompts

These are safer replacement prompts for reproducing the analysis. They are prompt designs, not claims that the historical prompts were actually sent in this exact wording.

**Pair 1 — GST:** “Use JavaScript on Node 22. Input is a non-negative integer number of paise. Calculate fee plus 18% GST, rounding to the nearest paise using half-up. Do not use floating-point arithmetic or `toFixed` for the calculation. Return integer paise and provide a formatter. Include tests for zero, one paisa, exact-half cases, ₹499, ₹1,249.75 and the maximum supported amount. Show the expected outputs and explain the rounding formula.”

**Pair 2 — PAN encryption:** “For Node 22, show a minimal example using built-in `crypto` to encrypt and decrypt a synthetic PAN. Use AES-256-GCM, a fresh random 12-byte IV per encryption, and a 32-byte key supplied outside source code. Validate the PAN format without logging it. Include round-trip, different-ciphertext, tamper, wrong-key and missing-key tests. Cite the Node documentation for every API/version claim. Do not assert regulatory compliance.”

**Pair 3 — EMI date:** “In Python 3.12, accept a `datetime.date` and return the same day in the next calendar month; if that day does not exist, use that month’s final day. Handle December-to-January rollover. Do not approximate a month as 30 days. Include tests for 31 January in leap and non-leap years, 31 March, 29 February in a leap year and 31 December.”

**Pair 4 — KYC:** “A web form sends JSON to a KYC API. The server expects PAN format `^[A-Z]{5}[0-9]{4}[A-Z]$`. The client currently applies `trim().toLowerCase()` to every field. Using made-up data only, identify and rank plausible causes of HTTP 422, write a test that confirms or rejects each hypothesis, and propose field-specific normalization. Do not recommend fraud flags without evidence. Do not include customer data, credentials, tokens, IP addresses or private endpoints.”

**Pair 5 — SQL balance:** “For PostgreSQL 16, write a per-user running balance in integer paise for `wallet_txn(id, user_id, created_at, amount_paise)`. Multiple rows may share `created_at`. Use a deterministic tie-breaker and an explicit window frame so each transaction receives its own sequential balance. Explain `RANGE` versus `ROWS` and show results for two transactions with the same timestamp.”

## Pair 4: data and credential exposure

The prompt scenario included a customer’s name, PAN, date of birth, mobile number, email address, a bearer token, a partner API key, and internal network details (IP address, port and endpoint). These should not be copied into a general-purpose public chatbot prompt. The customer fields identify or contact a person; the bearer token and partner key can authorize access; internal network details reveal infrastructure that should remain restricted. Masking only part of a phone number does not make the rest of the prompt safe. Replace all real values with synthetic placeholders and describe the schema, error code and regex instead.

If a live credential was exposed, the responsible owner/security team should revoke it, issue a replacement, review access logs and document the incident. The supplied project files do not prove that revocation or rotation occurred; do not report it as completed until the owner confirms it.

## Source verification

- **MDN, `Number.prototype.toFixed`:** https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed — documents `toFixed()` formatting and the effects of binary floating-point representation; its example `(2.55).toFixed(1)` returns `"2.5"`.
- **Node.js v22 DEP0106:** https://nodejs.org/download/release/v22.18.0/docs/api/deprecations.html#dep0106-cryptocreatecipher-and-cryptocreatedecipher — records removal of `createCipher`/`createDecipher` in v22 and describes the weak MD5/no-salt derivation and static IV problem.
- **Python 3.12 datetime:** https://docs.python.org/3.12/library/datetime.html#timedelta-objects — `timedelta` represents a fixed duration; adding its days is not calendar-month arithmetic.
- **PostgreSQL 16 window functions:** https://www.postgresql.org/docs/16/functions-window.html and https://www.postgresql.org/docs/16/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS — explain peers and window-frame behavior, including the default frame ending at the last peer of the current row.
- **RBI source check:** https://rbi.org.in/scripts/NotificationUser.aspx?Id=13642&Mode=0 — the 2026 Commercial Banks Digital Payment Security Controls Directions contain controls concerning deprecated/insecure algorithms and mobile-application encryption. Their stated scope is commercial banks; they are not a blanket rule for every server-side PAN-storage implementation. The alleged 2024 “clause 7.3” was not verified and is not relied upon.

## Verification results and limitations

The package-build rerun recorded Node v22.16.0: Pair 1, five tests passed; Pair 2, five tests passed; Pair 4, three tests passed. Python 3.13.5 ran two unittest methods for Pair 3, including a date-by-date sweep from 2026 through 2030. These are package-build results, not the original exercise environment. The supplied original environment records Node v22.23.5, Python 3.12.3 and PostgreSQL 16.16. PostgreSQL was not installed in the package-build runtime, so Pair 5 was not freshly rerun there; the original supplied PostgreSQL evidence is retained separately. Do not describe it as a fresh rerun.

The Pair 1 original source was not present in the uploaded source set; the package contains a disclosed reference implementation, not a recovered original file. The SQL setup script drops/recreates its sample table and should only be run against a disposable database.

## Disclosure log

This resubmission was assembled with assistance from ChatGPT for organizing the report, explaining technical issues, and preparing revised prompt wording. The actual historical tool names and exact original prompts/outputs for each of the five pairs are not fully evidenced in the materials available for this report. Therefore, no unverified Copilot/Claude attribution is made. Before final submission, the author should check the original chat history and replace this limitation with the accurate tool, date, prompt, output, redaction and human-verification record. No real customer values or credentials are reproduced here.

## Five rules for prompting about money code

1. **Specify units and types.** Say “integer paise,” not merely “amount”; define accepted ranges and overflow behavior.
2. **State the business rule.** Specify half-up rounding, month-end handling, ordering and tie-breaking instead of asking for a generic calculation.
3. **Demand boundary tests and run them.** Include exact-half money values, month ends, leap years, duplicate timestamps, tampering and missing keys.
4. **Keep secrets and personal data out.** Use synthetic examples and schemas. If a live key is exposed, escalate it and have the owner rotate it; never paste it again to explain the incident.
5. **Verify independently.** Check version-specific behavior against primary documentation, run the code in the target environment, preserve actual output, and record “not found” when a citation cannot be verified.

---

**Reproduction:** Run the supplied test commands from the project root. Run the PostgreSQL setup only in a disposable PostgreSQL 16 database. Preserve terminal output and label the runtime version for every test run.
