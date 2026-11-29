# STAGE 6 - SOURCE RECONCILIATION, REVISION 4.2.3 (r4.2.2 corrected; Phase 6A accepted)

Status: PROPOSAL (analysis), submitted for owner review. r4.2 supersedes r4.1 and r4 (kept unchanged as history). The owner ACCEPTED Phase 6A as a documentation deliverable; authorized implementation phases: NONE. r4.2.3 supersedes r4.2.2, r4.2.1 and r4.2 (kept unchanged as historical evidence). AUTHORIZED IMPLEMENTATION PHASES: NONE. Based on reading the supplied files; no code was executed. Companion to ROCEN-STAGE6-ARCHITECTURE-r4.2.3.md. Supersedes STAGE6-SOURCE-RECONCILIATION.md (r3, kept as history).
r4 additions: section 1 re-search result; section 5 (final envelope/AAD reconciliation with the original architecture, field by field); conflicts C-16..C-22; source evidence for the memory lifecycle.

## 1. Search for D1-D15, Appendix 50, vault contract, security gates (re-run for r4)
Re-run result: no new upload exists (the only upload is Rocen.zip) and a repeated search of the entire library again finds no D1-D15 / Appendix 50 / vault contract document. The owner has stated that no such document exists. Conclusion unchanged: nothing is invented, nothing is claimed reconciled with it.
Searched every file under `security/` (including `audits/`, `remediation/`, and `doc-backups-2026-10-18*`), `lib/`, `test/` and the root reports for
"D1-D15", "D13", "Appendix 50", "PRIVATE-NOTE-PROTECTION-DESIGN", "vault contract", "Section 17", "private note". Result: NOT FOUND as a document.
The only traces are (a) source comments: `session_note_access.dart` ("approved behavior (owner decisions D1-D4, D10; design Appendix 50)"),
`session_note_cipher.dart` (D6 provisional limits, D14 transient key copy), `session_security_manager.dart` (a note vault planned inside the library);
(b) the owner's chat messages (D13; later: five-step private-note creation workflow, context string, limits); (c) my own earlier proposals.
The owner has now stated that the document does not exist. Therefore: no contents are invented; no reconciliation with D1-D15 is claimed.
Missing decisions and what depends on them (all need owner approval or confirmation; none is "approved" by this analysis):
| ID | Known fragment | Source of the fragment | Architecture parts that depend on it |
|---|---|---|---|
| D1 | unknown (inside the "D1-D4" group about step-up/grants) | source comment | per-note step-up with the existing account password (13) |
| D2 | failure counter is in memory only, not reset by lock/unlock, resets on success/restart | source comment | grant failure policy (13) |
| D3 | unknown | "D1-D4" group | grant semantics (13) |
| D4 | unknown | "D1-D4" group | grant semantics (13) |
| D5 | none | - | unknown |
| D6 | numeric limits provisional; 1 MiB provisional ceiling | source comment | limits table (12) |
| D7-D9 | none | - | unknown |
| D10 | grant lifetime/lock policy (60 s idle, 5 min absolute, one active, five failures) | source comment | 13 |
| D11-D12 | none (the owner mentioned "D12/D15" as AAD-related) | owner message | AAD extra fields, 4.3 (DR-03) |
| D13 | app-private internal files, one encrypted file per note, encrypted manifest, no Hive for note content | owner message | 6, 7 |
| D14 | transient key copy inside the cryptography package cannot be zeroed from Dart | source comment | plaintext/key lifetime claims (13) |
| D15 | none (mentioned with D12 for AAD) | owner message | 4.3 (DR-03) |
| Appendix 50 | referenced as the design | source comment | everything above |
| Vault contract / security gates | the owner's five-step creation workflow and gate defaults (both gates false) | owner messages | 13 |

## 2. Document-precedence register
| Reference | What it defines | Controlling? | Conflicts (see section 3) |
|---|---|---|---|
| CRYPTO-ARCHITECTURE-FIXING.md, v6 "ARCHITECTURE FROZEN" (the latest statement per topic; v1-v5 are earlier drafts of the same file) | MK, KEKs, verifier, NEK/TEK, Envelope v2, trusted AAD, first-sync trust, rollback honesty, titles encrypted, clean cutover, stage order | YES for cryptography; where v1..v5 differ, the latest statement wins (v2 reversed v1 on titles; v5 made keyVersion inert; v6 added formatVersion/algorithmId to AAD and fixed recordType's trust source) | C-01..C-06, C-09 |
| Owner chat messages in this project (D13, context string, encoder primitive, limits, 5-step workflow, backup rules, no TEK reuse, one store_id, normal+private notes in one NEK vault, path_provider approval) | note-vault-specific decisions | YES for what they state (they are the only surviving note design); cited by message, not by D-number | C-02, C-03, C-04, C-07 |
| Original D1-D15 / Appendix 50 | note requirements and vault contract | would control if recovered; NOT AVAILABLE | section 1 |
| STAGE-5-COMPLETION-STATUS-2026-10-18.md and Stage 5 Handoff | Stage 5 contracts and open items; "STAGE 5 STATUS: NOT APPROVED" | YES for Stage 5 status; dependencies to verify | C-10 |
| SECURITY-DOCUMENTATION.md, CHANGELOG, WORKFLOW.md, PROMPT.md, audits/* | history, audits, scored findings | evidence/history; audits describe an earlier snapshot | C-08, C-11 |
| MULTI-DEVICE.md | product multi-device mode: "ABORTED FOR CURRENT RELEASE - BLUEPRINT ONLY" | controlling for the product decision; does not remove the crypto interoperability requirement | C-08 |
| Stage 6 proposal r1 (`STAGE6-DESIGN-PROPOSAL.md`) | Hive-style records, TEK for tasks, Keystore counter | HISTORICAL; owner rejected those points | C-04, C-05 |
| Stage 6 proposal r2 (`STAGE6-DESIGN-PROPOSAL-r2.md`) | file vault, key plan blocked, no rollback claim | HISTORICAL intermediate; its direction was approved in part | C-02, C-03 |
| My interim drafts `STAGE 6 DESIGN - r3/r4` (remediation/) and `STAGE 6 IMPLEMENTATION - PROPOSED.md` | refinements of r2 | HISTORICAL; superseded by ROCEN-STAGE6-ARCHITECTURE-r3.md | C-02, C-03 |
| Current source and tests | what exists | evidence only (not approved, not executed) | C-12 |
Rule applied: where two documents conflict, the conflict is recorded below with a resolution proposal; the newest document does NOT automatically win.

## 3. Conflict register
| ID | Conflict | Positions | Proposed resolution | Needs owner |
|---|---|---|---|---|
| C-01 | Stage 6 scope | Frozen architecture: Stage 6 = Envelope v2 + trusted AAD + first-sync trust (+ keyVersion inert). r2: persistence/files/manifest/authorization | One coherent Stage 6 with sub-phases 6A-6I; crypto envelope first | approve phases (DR-23) |
| C-02 | AAD trust | Frozen v2/v3/v6: AAD ONLY from locally trusted state, never from stored fields. r2/interim drafts: parse header, compare with manifest | AAD built from expected values; header is a claim (architecture 4.1-4.2) | confirm (DR-03) |
| C-03 | AAD encoding and context | v2 sketch: `"rocen:v2:note"` with 0x00 delimiters (ambiguous); v3 directive: length-prefixed canonical encoding; owner message: `rocen:note-envelope:v1` with 4-byte BE length prefixes, UTF-8 | owner message controls; ambiguous 0x00 form is superseded. The context string `rocen:v2:note` is NOT used | confirm replacement (DR-02) |
| C-04 | Titles | v1: visible+authenticated; v2 reversed to encrypted; v3 confirmed; r2/interim: encrypted; owner: prefer encrypted | encrypted for all notes; opaque rows; premise "older architecture recommends visible titles" applies only to the superseded v1 draft | confirm list design (DR-06) |
| C-05 | Record types | frozen: `note` (plain) and `encrypted_note`; owner now: every note encrypted with NEK, normal and private in one vault | `record_kind` note plus `visibility` normal/private; the old plain-note concept disappears; identifiers need owner approval | DR-19 |
| C-06 | Header fields | frozen v2 table: formatVersion, keyVersion (inert, not in AAD), algorithmId, recordType, nonce, tag; v6: formatVersion+algorithmId authenticated. r4: key_purpose, store_id, visibility, reserved, padded_len added; no key_version | header has BOTH key_version (inert, excluded) and key_purpose (authenticated); 59 bytes | DR-03 |
| C-07 | store_id vs vault_id | owner: one store_id, no second identifier without need | one store_id; second identifier only under sync option S2 | DR-04/DR-10 |
| C-08 | Multi-device | frozen: cross-device interoperability tiers; MULTI-DEVICE.md: product mode aborted; r2: purely local vault | local vault independent of GitHub; sync is a separate track with re-seal scope S1; no multi-device product mode assumed | DR-10 |
| C-09 | Freshness | frozen: per-device `lastKnownGeneration` map in Hive, honest first-sync gap; r2: encrypted manifest, no whole-store claim; owner: no claim without independent anchor | manifest chain + Local Trust Record; the final claim in architecture section 8 | DR-14, DR-22 |
| C-10 | Stage 5 status | docs/handoff describe progress; STATUS file: NOT APPROVED, nothing executed | treat Stage 5 items as dependencies to verify | DR-23 |
| C-11 | Source vs audit text | audits describe `publishNewState`, `_isHardened`, plaintext Hive captures; source no longer has them (fast-forward CAS; legacy boxes deleted by cutover) | rely on source for status; audits as history | none |
| C-12 | Legacy data | frozen v4: no migration, clean cutover; r2: detect-only; source: `CleanCutoverReset` DELETES `rocen_captures_box`/`rocen_todos_box` at startup | clean cutover controls and is implemented; confirm no distributed build holds real data | DR-13 |
| C-13 | Capacity vs fields | r4 manifest cap proof assumed 203-byte entries; adding sync trust field breaks the cap (2,100,224 padded) | manifest v1 stays lean; sync state separate | none (design fact) |
| C-14 | Rename semantics | r3/r4: "atomic no-overwrite rename" | Dart `File.rename` can replace an existing target; unique names + single writer + existence check; claim corrected | none |
| C-15 | Interim naming | owner calls the new document "r3"; my earlier interim files are also "r3/r4" | interim files are historical; this set is the consolidated r3 | none |

## 4. Source verification (read; not executed)
| Claim | Evidence in source |
|---|---|
| Persistence gate off | `database.dart`: `const bool protectedApplicationPersistenceAvailable = false`; `CaptureItem` is in-memory only |
| NEK/TEK labels | `domain_key_derivation.dart`: `rocen:v2:notes`, `rocen:v2:github_token`; HKDF-SHA256, salt = 32 zero bytes (RFC 5869 no-salt form) |
| Key owner | `session_key_material.dart`: `SessionKeyMaterial` holds `_nek`, `_tek` (SecureBytes) |
| Note cipher | `session_note_cipher.dart`: AES-GCM-256 direct call, random 96-bit nonce from `Random.secure()`, caller-supplied AAD, token + generation rechecks, 1 MiB provisional ceiling |
| Note access | `session_note_access.dart`: policy described in architecture section 13 |
| Clean cutover | `clean_cutover_reset.dart` deletes legacy boxes; `main.dart` opens only `rocen_settings_box` |
| GitHub service | `github_backup_service.dart`: `device_key.json`, `password_state.json`, note-file fetch functions, fast-forward-checked updates |
| Dependencies | `pubspec.yaml`: `cryptography ^2.7.0`, `hive`, `hive_flutter`, no direct `path_provider`; `pubspec.lock` is NOT in the supplied package |
| Strict JSON | `strict_json.dart` is authority-document specific; a vault parser is a new component |
| Stage 5 | STAGE-5-COMPLETION-STATUS: NOT APPROVED; Repair-12 historical result 304 passed / 80 failed / 4 skipped, release build failed in Gradle; no current execution evidence |

## 3b. Additional conflicts found for r4
| ID | Conflict | Positions | Proposed resolution | Needs owner |
|---|---|---|---|---|
| C-16 | key_version trust | frozen v5: keyVersion in the wire format, constant 1, inert, excluded from AAD; r3: constant but its trusted source was not stated | expected value is a compiled constant owned by the session library; header claim must equal it, checked before key access; never a selector | DR-26 |
| C-17 | Zeroization wording | source says best-effort zeroing and documents D14 (transient copy in the package); r3 test/threat wording said "zeroes plaintext" and "zeroed" for keys | realistic memory lifecycle G-M1..G-M5 replaces absolute wording in every Stage 6 document | DR-29 |
| C-18 | Seal counter location | r3: in the Local Trust Record; r3 manifest cap proof: not in manifest | its own record, reserve-before-seal, reset only with a new MK | DR-09, DR-31 |
| C-19 | NEK "exclusively for notes" vs note-vault metadata | owner: NEK for notes; manifest/journal/sync-state are note-vault metadata encrypted under NEK | interpretation: note-vault metadata is part of the notes domain; needs explicit confirmation | DR-27 |
| C-20 | One gate vs per-domain gates | source: single `protectedApplicationPersistenceAvailable`; owner: separate gates and key designs per domain | master switch plus per-domain gates (design only) | DR-28 |
| C-21 | Transaction ordering | r3: LTR updated "after commit" without exact order; counter placement unstated | exact 13-step ordering; LTR last; counter reserved first; LTR can never be ahead as a crash artifact | DR-30 |
| C-22 | Stage 5 dependency | r3 listed prerequisites generally; owner: no production persistence through unresolved Stage 5 boundaries | explicit S5-1..S5-14 register and binding integration rule | DR-32 |

## 4b. Additional source evidence (r4)
| Claim | Evidence |
|---|---|
| NotePlaintext memory behaviour | `session_note_cipher.dart`: `NotePlaintext.zero()` calls `zeroBytes` and drops the reference; `open()` copies the package's `List<int>` into a `Uint8List`, zeroes the package list, and disposes the NEK lease copy in `finally` |
| Key lease | `_leaseNek()` copies `nek.bytes`; `SecretKey(lease.copy)` is handed to the package, whose internal retention is not verifiable here (D14) |
| Stage 5 ledger | STAGE-5-COMPLETION-STATUS-2026-10-18.md section 3 and checklist section 9 (ledger rows 4, 5, 6, 7, 8, 9, 10; H-1, H-6, P-1, S-1) |
| Random nonce | `_randomNonce()` uses `Random.secure()` for 12 bytes |

## 5. Final envelope and AAD design reconciled with the ORIGINAL cryptographic architecture (r4 correction 5)
Source of "original": CRYPTO-ARCHITECTURE-FIXING.md, latest statement per topic (v6 frozen). "Owner" = the owner's written messages. D1-D15/Appendix 50 are unavailable; where a line would depend on them it says so.
| Original element (where) | Final r4 design | Verdict | Note |
|---|---|---|---|
| formatVersion authenticated in AAD (v6) | `format_version` header byte, in AAD | ADOPTED | parser selected only from the compiled supported set |
| keyVersion in wire format, constant 1, inert, NOT in AAD (v5) | `key_version` header byte, NOT in AAD; expected value is a compiled constant; header value never selects | ADOPTED + trust rule added (3.1.1) | the original did not name a trusted source; r4 does |
| algorithmId authenticated (v6) | `algorithm_id` header byte, in AAD | ADOPTED | unknown => fail closed |
| recordType from Rocen's traversal/intent, not payload (v6) | `record_kind` (0x01 note, 0x02 manifest only; DR-19) from the API's hardcoded intent, plus `visibility` as an AAD component from trusted state (never serialized) | MODIFIED | original `note`/`encrypted_note` collapse into kind + visibility because every note is encrypted (owner) |
| nonce 12 random, tag 16 | same | ADOPTED | |
| salt, kdf params (v2 table) | not in data envelopes; wrappers keep them | ADOPTED (scope clarified) | data keys are HKDF-derived |
| AAD never stored (v2/v3) | no AAD in the file; AAD rebuilt from trusted state | ADOPTED | r3 header-derived AAD was wrong and is fixed |
| noteId bound in AAD from a trusted source (v2/v3/v6) | 16 random bytes; from the committed manifest entry or a vault reservation | ADOPTED | original: traversal; local vault: manifest |
| generation from local trusted state (`lastKnownGeneration`) | note: manifest entry; manifest: Local Trust Record (m or m+1) | MODIFIED | detection scope in architecture section 8 |
| canonical length-prefixed encoding (v3) | `LP(x) = u32be(len)||x`, UTF-8, fixed order, 128-byte AAD | ADOPTED | supersedes the 0x00-delimited v2 sketch |
| context string `rocen:v2:note` (v2 sketch) | `rocen:note-envelope:v1` | REPLACED by the owner | AEAD domain separator, not an HKDF label |
| title encrypted for protected notes (v2/v3) | title inside the encrypted payload for all notes | ADOPTED + extended | owner: all notes encrypted |
| first-sync trust categories / TOFU (v4-v6) | local state table (4.5) now; remote categories in 6I | ADOPTED | no freshness claim on first observation |
| rollback honesty, no whole-store claim (v3/v5) | final claim in architecture 8 | ADOPTED | owner: no claim without an independent anchor |
| clean cutover, no migration (v4) | implemented `CleanCutoverReset` | ADOPTED | DR-13 asks the owner to confirm no real data exists |
| HKDF-SHA256, empty salt, labels `rocen:v2:notes` / `rocen:v2:github_token` | unchanged; NEK notes only, TEK token only | ADOPTED | no new label, no reuse |
| future domain keys "derived identically" (v3 diagram) | options in architecture 5.3; none approved | PROPOSAL | requires owner approval |
| per-device lastKnownGeneration map in Hive | manifest chain + LTR; the map is replaced by per-note generations in the manifest | MODIFIED | LTR is not an independent anchor |
| (not in original) `magic`, `reserved`, `key_purpose`, `padded_len`, `store_id` | authenticated header fields; `visibility` is an AAD component (C6) but NOT a header field (DR-12 Option B) | OWNER-LISTED ADDITIONS; DR-03 approved with change | D12/D15 unavailable |
| (not in original) manifest, quarantine, seal counter, LTR | new local-vault components | PROPOSAL | |
Interoperability: the local envelope is device-local (store_id). Cross-device interoperability of the MK, wrappers and HKDF keys is unchanged; note transport between devices uses a separate sync seal (6I, option S1), so no local-format decision constrains the original tiers.

## 6. Additional conflicts found in r4.1 (documentation only; none changes a format)
| ID | Conflict | Positions | Proposed resolution | Needs owner |
|---|---|---|---|---|
| C-23 | AAD terminology | r4 said "11-field AAD" and "11 header fields"; the encoding has 12 components (context + 11 data fields) and the header has 12 fields | terminology corrected in architecture 4.3; vectors decoded and verified by script; no byte changed | DR-03 |
| C-24 | Visibility exposure | owner listed `visibility` as an authenticated header field; owner then asked to minimize exposure | RESOLVED by the owner: Option B (not serialized, kept in the AAD from trusted state), DR-12 approved with change | closed |
| C-25 | "NOTE usable before a password" vs "normal notes need a session" and "every note encrypted at rest" | product requirement (5.3) vs owner decisions and the no-plaintext/no-new-key rules | alternatives S-A..S-D recorded; S-A proposed; the conflict is stated, not hidden | DR-33, DR-34 |
| C-26 | "No blanket password" vs encrypted persistence for TODO/YEAR/CLIP | product policy (5.4) vs session-gated encryption | recorded as a design requirement with a conflict for owner decision | DR-35 |
| C-27 | Meaning of a written Stage 5 disposition | r4: "closed or dispositioned by you in writing"; owner: a disposition is not evidence | DR-32 approved with change; five-way classification replaces the phrase | none (approved) |
| C-28 | Read-back wording | r3/r4 spoke of read-back "verification" without its limit | read-back goes through the OS cache; proves logical correctness only | DR-30 |
| C-29 | DR-09 and DR-14 recommendations | r4 recommended refuse-at-2^31 and a plain LTR | r4.1 recommends warn-then-refuse and, if a fourth record kind is accepted, a sealed LTR; both flagged as CHANGED and PENDING | DR-09, DR-14 |
| C-30 | Owner-status tracking | r4 register mixed proposals and approvals | every decision now carries OWNER STATUS (DR-23 approved roadmap only; DR-32 approved with change; others PENDING) | none |

## 7. Source snapshot used for this reconciliation
See STAGE6-6A-SOURCE-SNAPSHOT.txt: SHA-256 of every file under `lib/`, `test/`, `android/` (secrets excluded) and `pubspec.yaml`, with an overall digest. Git status could NOT be verified (no `.git` directory; the project was extracted from an archive). `pubspec.lock` is absent. Inspection is not runtime verification.

## 8. Conflicts and reconciliations added in r4.2 (documentation only)
| ID | Conflict | Positions | Resolution applied | Needs owner |
|---|---|---|---|---|
| C-31 | Header/AAD equality | r4.1 asserted "C1..C11 equal the header minus key_version" and listed a 59-byte header; Option B removes visibility from the header | assertion withdrawn; corrected: C1..C11 without C6 equal the 58-byte header minus key_version; C6 supplied separately; AAD bytes and AAD vectors unchanged, header vectors recomputed | none (owner change applied) |
| C-32 | Where the manifest's expectations come from | r4/r4.1 gave one table and relied on the LTR for store_id and generation, but the LTR is pending and its kind is not allocated | separate note and manifest mappings (4.2.1, 4.2.2); every manifest component has a source in every situation; without an approved anchor every open is first observation | DR-14 |
| C-33 | Header values as expectations in recovery | r4.1 recovery tried claims for orphans | no header value is an ordinary expectation; only manifest-derived candidates (4.2.5); everything else is retained in quarantine unopened | DR-36 |
| C-34 | Record kinds | r4.1 allocated 0x03 for a journal | only 0x01 and 0x02 exist; journal and LTR kinds need later approval | DR-11, DR-14 |
| C-35 | NEK scope | r4.1 left the LTR/counter/journal arguably inside NEK | NEK covers notes and the manifest only; LTR and counter are plain records or absent | DR-14 |
| C-36 | Original architecture versus first observation | frozen v4-v6: first-sync TOFU, no freshness claim | consistent: first observation is explicit, labelled, and used wherever no trusted expectation exists (4.2.4) | none |
| C-37 | Stage 5 classification | r4.1 gave S5-7 and S5-8 two statements each | exactly one classification per item; counts recomputed (6 unresolved dependency, 7 not tested, 1 deferred) | none |
| C-38 | Owner status | r4.1 register had 33 pending | owner responses applied: 5 approved, 7 approved with change, 24 pending (DR-36 added) | none |
Source snapshot: unchanged; see STAGE6-6A-SOURCE-SNAPSHOT.txt (no application source changed in this revision; Git status unverifiable; no analyzer/test/build/device run).

## 9. Conflicts and reconciliations added in r4.2.1 (documentation only)
| ID | Conflict | Positions | Resolution applied | Needs owner |
|---|---|---|---|---|
| C-39 | N1 single writer versus the frozen architecture's same-MK multi-device interoperability | frozen v1-v6: the NEK is derived identically on every device holding the MK; owner N1: exactly one designated writing device per MK/NEK | N1 is a restriction on WRITING; the derivation contract is unchanged; reading elsewhere is permitted in principle but has no mechanism (backups off, sync blocked); GitHub multi-device sync (6I) stays blocked | DR-37 (approved with change) |
| C-40 | "Device-bound enforcement" versus a shared symmetric key | owner requires device-bound enforcement; a holder of the MK can encrypt under the NEK regardless | a hardware-bound write gate for unmodified builds is proposed (DR-38); the cryptographic non-preventability is stated, not hidden; if enforcement cannot be implemented and verified, N1 returns to PENDING | DR-38 |
| C-41 | Per-device counter described as covering the global bound | r4/r4.1/r4.2 implied a 2x margin and a "covers about two devices" argument | withdrawn: the invocation limit is global per key; the counter is a diagnostic tripwire and is never described as global enforcement or proof of compliance | DR-09 pending |
| C-42 | Empty M(1) with a missing anchor | r4.2 auto-completed the anchor; the frozen architecture (v4-v6) says first observation is explicit and never creates freshness | auto-completion removed; a genuine interrupted creation is indistinguishable from a rollback to an empty manifest; the explicit first-observation procedure is required (4.2.3, 4.2.4, 7.4 R2) | none (owner finding applied) |
| C-43 | Recovery R3 fallback | R3 "else M(m)" allowed a silent fallback when M(m+1) existed but failed, contradicting "no silent fallback" elsewhere in the same document | corrected: M(m+1) existing but invalid => RECOVERY_REQUIRED at once; M(m) only when M(m+1) does not exist and M(m) verifies against the anchor | none |
| C-44 | "Atomic no-overwrite" from `File.rename` | r3-r4.2 claimed or implied no-overwrite from a pre-check plus rename | claim withdrawn; P-NOREPLACE via `link()`+`unlink()` through FFI with a capability probe and fail-closed behaviour (DR-39, approved with change for planning); temp and final in the same directory | DR-39 |
| C-45 | Sealed counter and its self-reservation | r4.2 listed C2b among variants | rejected and retired by the owner; plain counter or none; no inference about C1 versus C2a | DR-40 |
| C-46 | DR-32 wording drift | architecture integration rule, plan G-6D, roadmap and addendum still said "closed or dispositioned/accepted in writing" | removed; gate-eligible classifications per item (architecture 14.2); an owner acceptance of residual risk is never verification evidence; S5-8 is a PROPOSED treatment pending explicit acceptance | none |
| C-47 | Writer designation depends on the authority layer | N1 needs a reliable "created here versus restored here" fact | recorded as a dependency on the Stage 5 authority layer (S5-12); G-6D now requires S5-12 CLOSED-VERIFIED | DR-38 |
| C-48 | Package completeness | the r4.2 submission presented seven of the ten listed files | the complete ten-file package is submitted; the plan and roadmap needed wording corrections and are r4.2.1 versions with their changes listed | none |
| C-49 | Quarantine journal and anchor record kinds | r4.1 allocated 0x03 | only 0x01 and 0x02 exist; no journal, anchor or counter record kind is allocated | DR-11, DR-14 |
Source snapshot: unchanged by this revision; see STAGE6-6A-SOURCE-SNAPSHOT.txt. Git status could not be verified; `pubspec.lock`, the Flutter version and the Android API levels remain unresolved inputs; no analyzer, test, build or device run was performed.

## 10. Conflicts and reconciliations added in r4.2.2 (documentation only; no owner decision changed)
| ID | Conflict | Positions | Resolution applied | Status |
|---|---|---|---|---|
| C-50 | Counter crash behaviour | architecture 3.6.4 said a crash can only overcount; 3.6.6 admitted Hive durability is unverified and restored state can be older | the overcount-only claim is CONDITIONAL on a durably persisted reservation; durability levels D0-D3 defined; uncertain counter state fails closed; nothing is claimed durable today | DR-09/DR-30 PENDING |
| C-51 | Retry accounting | "failed attempts count" did not separate retries, abandoned reservations and recommits | every NEW actual GCM invocation needs its own reservation; recommitting existing ciphertext is not an invocation; no refunds; operation, crash and test tables aligned | DR-09 PENDING |
| C-52 | Threat-model rows 32 and 53 | the counter was described as preventing nonce reuse; a modified-app reuse was described as a small random-collision probability | rows split into accidental collision, RNG failure, counter loss, counter rollback, a second writer, deliberate reuse; deliberate reuse is stated as catastrophic for GCM and not preventable by this design | informational |
| C-53 | N1 versus offline recovery | DR-37 requires device-bound single-writer enforcement; the recovery phrase is static and offline | global exclusivity cannot be cryptographically enforced offline; N1 is a product restriction enforced behaviourally for unmodified builds only if verified; DR-37 stays conditional; enforcement UNSATISFIED; 6E and 6I BLOCKED; N2 not adopted (DR-42) | DR-37 conditional; DR-42 PENDING |
| C-54 | Hardware key versus global exclusivity | r4.2.1 implied the hardware key enforces single-writer | a hardware key proves properties of one key; global exclusivity rests on the origin rule and the flows; local attestation protects only unmodified flows | DR-38 PENDING |
| C-55 | C0 eligibility | C0 was listed as a variant without a production statement | C0 is INELIGIBLE FOR PRODUCTION PERSISTENCE under the current random-nonce design unless DR-09 supplies an approved per-key budget policy | DR-09 PENDING |
| C-56 | Shorthand "P1" | used for the DR-39 no-replace option, the existing P1 cipher tests and the P0/P1/P2 blocker tiers | P1-CIPHER, P2-ACCESS, P-NOREPLACE (DR-39) and BLOCKER-0/1/2; glossary in the architecture | none |
| C-57 | Manifest scope and source identity | the r4.2.1 manifest could be read as covering the whole package or as verified source | the manifest covers application source files only (145 files); the documentation package has a separate inventory; the digest is not a correctness proof; the modified source tree was not present in this session, so only internal consistency and 129 of 145 entries (identical to the original upload) were checked | informational |
| C-58 | Changelog inventory | the document inventory at the top of the changelog listed r3-era files as current | the changelog is restructured: current r4.2.2 inventory, r4.2.1 inventory as historical, the original inventory kept as a historical record | corrected |
| C-59 | Documentation completeness | earlier submissions listed files that were not all presented | the r4.2.2 ZIP contains exactly the ten principal files; the correction report accompanies it separately | corrected |
Facts that could not be established are recorded, not invented: `pubspec.lock`, Flutter version and supported Android API levels are unavailable; the origin fact (created versus restored) in the authority layer is UNVERIFIED; hard-link support and fsync behaviour per Android version are UNVERIFIED; Hive durability is UNVERIFIED.

## 11. Conflicts and reconciliations added in r4.2.3 (documentation only; no owner decision changed)
| ID | Conflict | Positions | Resolution applied | Status |
|---|---|---|---|---|
| C-60 | Replay protection versus process restart | r4.2.2 relied on an in-memory consumed-challenge registry, which is lost at termination; the owner requires replay rejection across restart | process-incarnation identifier signed into every challenge, with the in-memory set, a monotonic-clock expiry and state binding; persisted logs and sequences evaluated and not proposed (rollback and durability dependence); operation, writer, store and state binding preserved; documented for review, not approved; tests ATT-19..ATT-21 | DR-38 PENDING |
| C-61 | Source-manifest scope | the r4.2.2 manifest (145 files) mixed application source with 21 generated Gradle caches under `android/.gradle/` | application-source manifest corrected to 124 files, aggregate digest `505db45c98e13c82def31f5285ff4a02809d713a303bfc7289f62820ce25151c`; the 21 caches inventoried separately; no build outputs were present; the original manifest and ZIP preserved as history; not independent verification | informational |
| C-62 | DR-35 wording | architecture 16 said "Until DR-35 is decided" although DR-35 option (i) is APPROVED WITH CHANGE | rewritten as the approved policy: five tabs accessible, TODO/YEAR/CLIP session-only until separately approved, complete Settings before and after setup, scratch notes explicitly temporary | none (corrected) |
| C-63 | Domain keys and gates | approvals of domain-key separation and of gate names could be read as authorizing implementation | stated that neither authorizes implementation or activation; DR-05 stays PENDING; every gate false | none |
| C-64 | Revision naming | the owner asked to preserve the original r4.2.2 manifest and digest | the corrected package is labelled r4.2.3; the r4.2.2 package is untouched; the correction report keeps the file name the owner specified | none |
Pending and unchanged: DR-36, DR-42, DR-17, DR-33, DR-34, DR-09, DR-14, DR-30, DR-38 and every other undecided decision.
