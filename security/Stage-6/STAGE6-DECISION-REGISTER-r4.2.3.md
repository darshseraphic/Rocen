# STAGE 6 - DECISION REGISTER, REVISION 4.2.3 (owner decisions preserved; submitted for review)

Status: PROPOSAL document recording OWNER STATUS per decision. Supersedes STAGE6-DECISION-REGISTER-r4.2.2.md (kept unchanged as historical evidence, as are r4.2.1, r4.2, r4.1, r4 and the original). A proposed resolution is never an approval. No owner decision was reset, reinterpreted or broadened in this revision; the exact previously recorded status and conditions are preserved.
AUTHORIZED IMPLEMENTATION PHASES: NONE. Every decision's implementation authorization status is NONE. Nothing is IMPLEMENTED or VERIFIED. P1-CIPHER and P2-ACCESS denote the existing cipher and access code; P-NOREPLACE denotes the DR-39 primitive (called "P1" in r4.2.1).

## Owner status summary (42 decisions)
| Status | Decisions |
|---|---|
| APPROVED (5) | DR-02, DR-23, DR-25, DR-26, DR-29 (DR-23 is a roadmap only) |
| APPROVED WITH CHANGE (9) | DR-03, DR-12, DR-19, DR-27, DR-28, DR-32, DR-35, DR-37, DR-39 (DR-37 is CONDITIONAL on actual device-bound single-writer enforcement and verification; DR-39 is for implementation PLANNING only) |
| REJECTED / RETIRED (1) | DR-40 |
| PENDING (27) | DR-01, DR-04, DR-05, DR-06, DR-07, DR-08, DR-09, DR-10, DR-11, DR-13, DR-14, DR-15, DR-16, DR-17, DR-18, DR-20, DR-21, DR-22, DR-24, DR-30, DR-31, DR-33, DR-34, DR-36, DR-38, DR-41, DR-42 |
Explicitly PENDING and not approved: DR-09, DR-14, DR-30, DR-33, DR-34, DR-36, DR-38 and DR-42. C1 versus C2a is pending DR-14; C0 is INELIGIBLE for production persistence; C2b stays retired. Phase 6E and Phase 6I are BLOCKED. Phase 6B is not authorized.
Blocked by missing evidence or inputs: DR-17 (no `pubspec.lock`, Flutter version or API levels), DR-37 (enforcement unverified), DR-38 (replay-protection mechanism not yet approved, hardware attestation not verified, S5-12 not CLOSED-VERIFIED, device tests not run), DR-09/DR-30 (reservation durability unverified).


r4.2.3 consistency statements: DR-36, DR-42, DR-17 and every other undecided decision remain PENDING until separately resolved. Approval of domain-key separation (as a principle) and of persistence-gate names and semantics (DR-28) does NOT authorize their implementation or activation; DR-05 (the key plan for TODO, CLIP, YEAR and ideas) remains PENDING and every gate stays false. DR-33 and DR-34 remain PENDING (recommended directions recorded only). The corrected package is labelled r4.2.3; the original r4.2.2 package is preserved unchanged.

## Decision index (Decision ID | decision text | current owner status | conditions | dependencies | implementation authorization)
Options considered, rationale and security consequences for each decision are in the block under its ID below.
| ID | Decision | Owner status | Conditions | Dependencies | Implementation authorization |
|---|---|---|---|---|---|
| DR-01 | Controlling reference for note requirements | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-02 | Version naming | APPROVED | none recorded | none stated | NONE (documentation only) |
| DR-03 | Envelope and AAD field definitions, encoding and ordering | APPROVED WITH CHANGE | revise to match DR-12 Option B; define the complete expected-value mapping separately for note and manifest records, including initial vault creation and first-observation recovery | none stated | NONE (documentation only) |
| DR-04 | Identifiers | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-05 | Keys for TODO, clipboard, media, events, ideas | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-06 | Note list and title handling | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-07 | Tombstones at the 10,000 limit | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-08 | Retained manifests | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-09 | Seal-counter policy, persistence, threshold and reset | PENDING | none recorded (PENDING) | DR-14, DR-31, DR-30 | NONE (documentation only) |
| DR-10 | Sync envelope scope (6I) | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-11 | Quarantine journal | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-12 | Readable metadata and confidentiality | APPROVED WITH CHANGE | Option B: visibility not serialized, retained in the AAD from trusted expectations only; document the metadata that remains visible | none stated | NONE (documentation only) |
| DR-13 | Legacy data and clean cutover | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-14 | Local Trust Record (LTR) and its security limitations | PENDING | none recorded (PENDING) | DR-03, DR-19, DR-27, DR-09, DR-30 | NONE (documentation only) |
| DR-15 | P2-ACCESS grant policy confirmation | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-16 | Storage and resource limits | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-17 | Android API levels, path_provider dependency and platform requirements | PENDING | none recorded (PENDING) | the lock file, a build, devices | NONE (documentation only) |
| DR-18 | Purpose for private-note creation | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-19 | Record type identifiers | APPROVED WITH CHANGE | note 0x01 and manifest 0x02 only; journal and LTR record kinds need their own later approval | none stated | NONE (documentation only) |
| DR-20 | Automatic removal policy | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-21 | Media | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-22 | Rollback claim and any freshness anchor | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-23 | Phases 6A-6I | APPROVED as a roadmap only | roadmap only; does not authorize any phase | none stated | NONE (documentation only) |
| DR-24 | Manifest rewrite cost at capacity | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-25 | Vault JSON parser | APPROVED | none recorded | none stated | NONE (documentation only) |
| DR-26 | Trusted source of the expected key_version | APPROVED | a header value must never select key material | none stated | NONE (documentation only) |
| DR-27 | NEK scope includes note-vault metadata | APPROVED WITH CHANGE | NEK covers notes and the manifest; LTR and counter outside this scope unless DR-14 is approved and the architecture explicitly revised | none stated | NONE (documentation only) |
| DR-28 | Per-domain gates | APPROVED WITH CHANGE | names and semantics only; all gates stay false; no implementation or activation | none stated | NONE (documentation only) |
| DR-29 | Memory-lifecycle wording | APPROVED | with its explicit limitations | none stated | NONE (documentation only) |
| DR-30 | Exact transaction ordering and crash-recovery behaviour | PENDING | none recorded (PENDING) | DR-09, DR-14, DR-31 | NONE (documentation only) |
| DR-31 | Seal-counter reset trigger | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-32 | Stage 5 integration restrictions | APPROVED as a principle, WITH CHANGE | five-way classification; owner disposition never substitutes for verification evidence; accepted residual risk documented with consequences | architecture 14 | NONE (documentation only) |
| DR-33 | Pre-password and public-state NOTE scope | PENDING (final owner decision outstanding) | none recorded (PENDING) | DR-34, DR-35 | NONE (documentation only) |
| DR-34 | Scratch-note import into the vault and lifecycle | PENDING (recommended direction recorded) | none recorded (PENDING) | DR-33 | NONE (documentation only) |
| DR-35 | Product access policy: individual-resource protection | APPROVED WITH CHANGE | option (i); no plaintext persistence; no passwordless device-only authority | DR-05, DR-33 | NONE (documentation only) |
| DR-36 | Reviewed restore of unauthenticatable orphan files (new in r4.2) | PENDING | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-37 | Cross-device nonce policy N1 (new numbering in r4.2.1) | APPROVED WITH CHANGE (conditional) | CONDITIONAL on actual device-bound single-writer enforcement implemented and verified; otherwise returns to PENDING; 6E and 6I blocked; counter is a tripwire only | DR-38, DR-41, DR-17 | NONE (documentation only) |
| DR-38 | Device-bound writer authorization mechanism (new in r4.2.1) | PENDING | none recorded (PENDING) | S5-12 and the authority origin fact, DR-17 (Keystore by API level), DR-41 | NONE (documentation only) |
| DR-39 | Atomic no-replace finalization primitive (named P-NOREPLACE; called "P1" in r4.2 | APPROVED WITH CHANGE (for implementation planning only) | implementation planning only; same filesystem; same directory preferred; existing destination fails; crash-after-link handled; sync documented; probe; fail closed; no File.rename fallback; not impleme | DR-17 (API levels), DR-20 (TEMP-DUPLICATE handling), device tests | NONE (documentation only) |
| DR-40 | Sealed counter variant C2b (new in r4.2.1) | REJECTED / RETIRED | retired; a plain counter may remain only as a diagnostic tripwire; no silent reset to zero | none stated | NONE (documentation only) |
| DR-41 | Replacement-device and lost-device recovery: rekey and vault migration (new in r | PENDING; NOT DESIGNED | none recorded (PENDING) | none stated | NONE (documentation only) |
| DR-42 | Global writer-exclusivity model and the device-scoped key alternative N2 (new in | PENDING | none recorded (PENDING) | DR-37, DR-38, DR-41, S5-9, S5-12 | NONE (documentation only) |

## Decision blocks
Field legend: Source | Current implementation | Options considered | Security | Availability | Compatibility | Recommended (proposal) | Reason | Proceed without? | Owner approval required? | Dependencies | Owner action. DR-42 is new in r4.2.2.

### DR-01 Controlling reference for note requirements
**OWNER STATUS: PENDING.**
Source: owner messages; D1-D15/Appendix 50 absent. Impl: source comments cite D1-D4, D6, D10, D14. Options: (a) owner messages are the sole controlling record;
(b) owner reconstructs the missing decisions in writing. Security: (a) leaves gaps filled by my proposals. Availability: none. Compat: none.
Recommended: (a) now, (b) before 6E. Reason: cannot invent decisions. Proceed without? 6A/6B yes, 6E no. Approval: YES.

### DR-02 Version naming
**OWNER STATUS: APPROVED.**
Owner response: Approved as proposed: wire `format_version` 0x01; `rocen:v2:*` is the protocol generation; context `rocen:note-envelope:v1`.
Effect in r4.2: The three "v" numbers are independent and fixed.

Analysis retained from r4.1 (history; where it conflicts with the owner response above, the response controls):
Source: frozen architecture ("Envelope v2", labels `rocen:v2:*`), owner context `rocen:note-envelope:v1`. Impl: labels v2 in source. Options: (a) wire format_version 0x01,
labels' v2 = protocol generation, context v1 = domain string version; (b) wire format_version 0x02. Security: equal if documented; (b) invites confusion with label namespace.
Availability: none. Compat: no shipped data. Recommended: (a). Reason: clean cutover means no v1 envelope exists; first shipped format = 1. Proceed without? 6B no (affects vectors).
Approval: YES.

### DR-03 Envelope and AAD field definitions, encoding and ordering
**OWNER STATUS: APPROVED WITH CHANGE.**
Owner response: Owner change: retain the twelve-component, 128-byte AAD contract but revise it to match DR-12 Option B; define the complete expected-value mapping separately for note and manifest records, including initial vault creation and first-observation recovery.
Effect in r4.2: Done in architecture r4.2: header 58 bytes; AAD unchanged at 128 bytes with C6 `visibility` supplied only from trusted state; corrected header/AAD correspondence (C1..C11 without C6 equals the header without key_version); separate note and manifest mappings (4.2.1, 4.2.2); initial creation (4.2.3); first-observation adoption (4.2.4); orphan authentication (4.2.5); five known-answer vectors (test plan r4.2). The vector set remains subject to Phase 6B review.

Prior analysis: preserved unchanged in STAGE6-DECISION-REGISTER-r4.1.md (history). It is not repeated here because parts of it (59-byte header, 11-field wording, record kind 0x03, visibility as a header claim) are superseded by the owner response above.

### DR-04 Identifiers
**OWNER STATUS: PENDING.**
Source: owner (one store_id). Impl: none. Options: (a) one device-local store_id; (b) add account-level vault_id. Security: (b) needed only for sync option S2. Availability: (b) needs
distribution of the id. Compat: (b) new remote metadata. Recommended: (a). Reason: no demonstrated need except under S2, which is not recommended. Proceed without? Yes through 6E.
Approval: YES to confirm.

### DR-05 Keys for TODO, clipboard, media, events, ideas
**OWNER STATUS: PENDING.**
Source: frozen architecture (future domain keys "derived identically"), owner (no reuse of TEK; NEK only notes; no new labels without approval). Impl: only NEK/TEK. Options: A per-domain HKDF
keys; A' one shared key; B per-record DEK; C per-file key for media. Security/availability/compat: architecture 5.3. Recommended: A for small records, C for media later; reject A'.
Reason: strongest separation, no stored state, same derivation on every device. Proceed without? 6A-6E yes; 6F no. Approval: YES (protocol change: new labels, SessionKeyMaterial fields).

### DR-06 Note list and title handling
**OWNER STATUS: PENDING.**
Source: frozen v2/v3 (titles encrypted), owner. Impl: none. Options: (a) decrypt only the visible window after unlock, no title cache; (b) title cache in manifest (cap or entry limit must shrink: with titles the 10,000
worst case exceeds 2 MiB); (c) visible authenticated titles (rejected). Security: (a) none leaked; (b) larger manifest, bigger rewrite. Availability: (a) per-row decrypt cost, bounded. Compat: none.
Recommended: (a). Reason: preserves the 2 MiB/10,000 proof. Proceed without? 6C yes, 6E no. Approval: YES (UX change).

### DR-07 Tombstones at the 10,000 limit
**OWNER STATUS: PENDING.**
Source: owner ("never silently discard tombstones"). Impl: none. Options: (a) refuse creation when full, no compaction; (b) explicit fresh-verified, user-confirmed compaction. Security: (b) weakens resurrection
detection. Availability: (a) a vault of only tombstones is permanently full. Compat: none. Recommended: (a) for 6B-6E; revisit (b) with evidence. Reason: honesty and simplicity. Proceed without? Yes.
Approval: YES.

### DR-08 Retained manifests
**OWNER STATUS: PENDING.**
Source: owner ("retain previous verified manifests"). Impl: none. Options: 2, 3, 5 total. Security: more retained = longer life of deleted ciphertext. Availability: more = more recovery options.
Recommended: 3 total. Reason: balance. Proceed without? 6C no. Approval: YES.

### DR-09 Seal-counter policy, persistence, threshold and reset
**OWNER STATUS: PENDING.**
Question: is a nonce-budget counter warranted, and if so where it lives, what it counts, what happens at the threshold, and when it resets.
Source: NIST SP 800-38D (at most 2^32 random-nonce encryptions per key); owner correction 4. Current implementation: none; `SessionNoteCipher` generates 12 random bytes per seal from `Random.secure()`.
Facts and numbers: one save = 2 seals (note + manifest); delete = 1; (a sealed LTR, DR-14 option b, would add 1). 10 commits per minute for a year is about 10.5 million seals, so 2^31 is about 194 years away; a runaway bug at 100 seals per second would reach 2^31 in about 248 days.
Questions and answers: (i) Is it worth the complexity? Only as a bug tripwire; the mathematical bound is not realistically reachable by honest use; a commit-rate limit addresses the same bug class more simply. (ii) Plain or sealed record? Plain means a local writer can lower it (consequence: the tripwire is lost, nothing else); sealed under the NEK makes tampering evident (a corrupt record triggers the lower-bound rebuild) at one more seal per update; ties to DR-14. (iii) Durability of the reservation: the plan relies on a `rocen_settings_box.put` being on disk before sealing; Hive's flush/crash behaviour is UNVERIFIED here and must be tested. (iv) Threshold behaviour: refusing writes at 2^31 is a permanent write lock until rotation exists, which is a severe availability consequence for a tripwire; warning earlier and refusing later, or only warning, are alternatives. (v) Reset: only when the MK changes; trigger is DR-31; no way to reset by the user. (vi) Multi-device: counts one device; the global total is unknown; the 2x margin covers about two devices; no cross-device counter exists. (vii) A lost record is rebuilt as a lower bound from `manifest_gen`, so it can undercount.
Options: (a) separate plain record, reserve-before-seal, refuse at 2^31, rebuild as a lower bound; (b) as (a) but warn at 2^30 and refuse at 2^31, or warn only; (c) as (a) with the record sealed under the NEK; (d) no counter, only a commit-rate limit and a documented bound; (e) per-record data keys (each note under its own wrapped key): does NOT remove the NEK budget because each write still seals a wrap under the NEK, so it is not an alternative here.
Security: (a)-(d) are tripwires, not guarantees. Availability: threshold refusal locks writes. Compatibility: a new Hive record (a, b, d) or a new record kind (c).
Recommended (proposal; CHANGED from r4, which recommended refuse-only): (b) warn-then-refuse is the least harmful form of (a); pair with the commit-rate limit; decide plain vs sealed together with DR-14. Reason: preserves the tripwire without making an unlikely event a silent permanent lock. Proceed without? 6B yes; 6C NO. Owner approval: YES. Dependencies: DR-14, DR-31, DR-30. Evidence required before acceptance: Hive write durability test, crash-injection of the reservation, counter-reset tests.
r4.2 note: the counter is outside the NEK scope (DR-27): a plain, non-secret record or nothing; a sealed counter would need DR-14 approval and an architecture revision. There is no global per-key counter and none is assumed (per-device tripwire only). Hive durability is NOT assumed. Interaction with DR-14 and DR-30: architecture 7.6. Must be resolved before Phase 6C.
r4.2.1 note (owner responses applied; DR-09 stays PENDING): variant C2b (sealed counter) is REJECTED and retired, so no sealed-counter or windowed self-reservation design exists. The counter is a plain diagnostic tripwire only: not tamper-resistant, not a rollback defence, not global enforcement and not proof of compliance with the GCM invocation limit (the limit is global per key; a per-device counter cannot enforce it; the policy is DR-37 with DR-38). Counting rules: every actual GCM invocation, including failed, abandoned and uncommitted attempts; reservation precedes encryption; nothing is refunded; the invocations per operation are tabulated in architecture 3.6.3. Missing or corrupt counter state never resets silently to zero: COUNTER_UNKNOWN blocks writes until a visible recovery reseeds it (options in 3.6.5, value undecided). Persistence, crash, restoration and rollback behaviour are documented in 3.6.6 and must be verified before Phase 6E. Hive durability is not assumed. Open for the owner: threshold behaviour (warn/refuse), the COUNTER_UNKNOWN reseed value, the reset trigger (DR-31), the commit-rate limit.
r4.2.2 note (stays PENDING): overcount-only crash behaviour is CONDITIONAL on the reservation having been durably persisted before encryption; a Hive write returning is not proof of durability, so no durability property is established today and uncertain counter state fails closed (no production encryption writes, no silent reset or rollback). Reservation precedes every NEW actual GCM invocation: failed attempts and re-encryption retries count again, abandoned reservations are never refunded, and recommitting already-generated ciphertext is not an invocation (architecture 3.6.3, 3.6.4). The counter is a diagnostic tripwire only: not tamper-resistant, not global, not proof of the total under a shared NEK, not proof against rollback. C0 is INELIGIBLE for production persistence unless DR-09 supplies an approved per-key budget policy; C1/C2a remain proposals. Open for the owner: the reservation primitive (Hive versus an fsync-capable file; a separate approval), the required durability evidence level, threshold behaviour, the reseed value, the reset trigger (DR-31).

### DR-10 Sync envelope scope (6I)
**OWNER STATUS: PENDING.**
Source: frozen multi-device interoperability; MULTI-DEVICE.md aborted. Impl: remote note fetch/update helpers only. Options: S1 re-seal under a distinct sync context; S2 shared account-level id.
Security: S1 keeps local store_id per device; S2 needs trusted id distribution. Availability: S1 doubles crypto per sync. Compat: S1 needs a new AEAD context string (approval). Recommended: S1.
Proceed without? Yes through 6E. Approval: YES (before 6I).

### DR-11 Quarantine journal
**OWNER STATUS: PENDING.**
Source: owner (opaque quarantine names, no details in filenames). Impl: none. Options: (a) encrypted journal (a record kind that is NOT allocated and needs its own approval, 5,000 items cap); (b) none; files identified only by their headers.
Security: (a) keeps recovery details encrypted; (b) headers expose note id/gen/visibility. Availability: (a) a full or corrupt journal blocks quarantine metadata (vault goes read-only recovery).
Recommended: (a). Proceed without? 6C no. Approval: YES.
r4.2 note: DR-19 allocates only kinds 0x01 and 0x02; a quarantine journal needs its own kind approval. Without it, quarantined files have opaque names and no metadata record.

### DR-12 Readable metadata and confidentiality
**OWNER STATUS: APPROVED WITH CHANGE.**
Owner response: Owner choice: Option B. Remove `visibility` from the serialized header while retaining it in the AAD, sourced only from trusted expectations; document the metadata that remains visible.
Effect in r4.2: Done: 3.2, 3.3 (readable-metadata list), 4.6. Option C and D not chosen. Consequence recorded: recovery of an ahead file tries visibility in {entry.vis, opposite}.

Prior analysis: preserved unchanged in STAGE6-DECISION-REGISTER-r4.1.md (history). It is not repeated here because parts of it (59-byte header, 11-field wording, record kind 0x03, visibility as a header claim) are superseded by the owner response above.

### DR-13 Legacy data and clean cutover
**OWNER STATUS: PENDING.**
Source: frozen v4 section 6; owner statement (dev data disposable); impl: `CleanCutoverReset` deletes legacy boxes. Options: (a) confirm no distributed build stored real data; clean cutover stands; (b) if one did, a separate migration
design with consent. Security: silent deletion is acceptable only for disposable data. Availability: (b) adds a flow. Compat: (a) none. Recommended: (a) with owner confirmation. Proceed without? 6B-6D yes; shipping the cutover
to real users no. Approval: YES (confirmation).

### DR-14 Local Trust Record (LTR) and its security limitations
**OWNER STATUS: PENDING.**
Question: what trusted local state records the highest committed manifest, where it is stored, how it is protected, and what it can and cannot claim.
Source: frozen v3 (per-device `lastKnownGeneration` in Hive); owner (no whole-store rollback claim). Current implementation: none; `rocen_settings_box` is plain Hive.
What the LTR does: records {store_id, manifest_gen, manifest_sha256}; lets recovery choose between manifest m and m+1 and detect a manifest older than this device's own mark; separates "first observation" from "known state". It is written last, so a crash can leave it one behind, never ahead (architecture 7.2).
Limitations (all remain true under every option): not an independent freshness anchor; a root attacker or any actor able to write both the vault directory and the Hive box defeats it; a whole app-data snapshot restore restores both; clearing app data clears both; it says nothing on first observation; with `allowBackup=false` it is not restored by backup, but that prevention is not verified; Hive's crash behaviour is unverified.
Options: (a) plain Hive record: tampering is silent (a local writer can set any value) and only lowers detection; (b) the LTR sealed under the NEK as a fourth record kind stored as a value in Hive: forging needs the NEK, any edit becomes an AEAD failure that is treated as "corrupt LTR" (ADOPTION_REQUIRED), replay of an older sealed LTR remains possible; costs one more seal per commit (counter k = 3) and needs a new kind and AAD; unlock availability is unaffected because every vault operation already needs the NEK; (c) no LTR: the manifest chain alone detects mixed sets but not a manifest rolled back while consistent.
Security: (b) > (a) > (c) for tamper evidence; none defeats replay or whole-store restore. Availability: (b) a corrupt record leads to an adoption prompt, as (a) does after Hive loss. Compatibility: (b) adds a record kind (touches DR-03, DR-19, DR-27).
Recommended (proposal, CHANGED from r4): (b) if the owner accepts a fourth record kind; otherwise (a). Reason: the sealed form closes silent forgery at almost no availability cost; neither form is represented as a rollback defence beyond architecture section 8. Proceed without? NO for 6C. Owner approval: YES. Dependencies: DR-03, DR-19, DR-27, DR-09, DR-30. Owner action: choose (a), (b) or (c) and state whether a fourth record kind is acceptable.
r4.2 note: the LTR record kind is not allocated (DR-19) and NEK does not cover an LTR (DR-27). Option (b) therefore needs three approvals: DR-14, a record-kind approval and an explicit NEK-scope revision. Variants C0 (no anchor), C1 (plain), C2 (sealed) and their effect on the manifest AAD (4.2.2) and recovery are in architecture 4.5 and 7.6. Must be resolved before Phase 6C.
r4.2.1 note (stays PENDING): C2b is rejected; C1 (plain anchor) versus C2a (sealed anchor, needs a record kind and a NEK-scope revision) remains open and nothing is inferred from C2b's retirement. An empty verifying M(1) with no anchor is NEVER completed automatically: it requires the explicit first-observation procedure (4.2.3, 4.2.4), because a genuine interrupted creation cannot be told from a rollback. The recovery rule R3 never falls back to M(m) when M(m+1) exists but fails (7.4).
r4.2.2 note (stays PENDING): C0 (no anchor, no counter) is INELIGIBLE FOR PRODUCTION PERSISTENCE under the current random-nonce design; C1 and C2a are proposals subject to counter durability, rollback, missing/corrupt state, recovery, device evidence and the global budget; C2a is not approved because C2b was retired; C2b is REJECTED / RETIRED and is historical only. Empty M(1) with a missing LTR never establishes an anchor automatically; a newer manifest that exists but fails never triggers a fallback.

### DR-15 P2-ACCESS grant policy confirmation
**OWNER STATUS: PENDING.**
Source: source comments citing missing D-numbers (60 s idle, 5 min absolute, one grant, 5 failures, in-memory counter). Impl: `session_note_access.dart`. Options: confirm as is / change. Security/availability: as documented there.
Recommended: confirm, since the owner's own workflow relies on it. Proceed without? 6D no. Approval: YES (confirmation).

### DR-16 Storage and resource limits
**OWNER STATUS: PENDING.**
Source: owner limits approved (note, title, bucket, combined count, manifest); others are my proposals (256 MiB total, reserves, quarantine caps, concurrency). Options: as in architecture 12. Recommended: proposed values.
Proceed without? 6C no. Approval: YES for the proposed rows.

### DR-17 Android API levels, path_provider dependency and platform requirements
**OWNER STATUS: PENDING.**
Question: which Android API levels are supported, which `path_provider` version is added, and what platform requirements (backup, storage location) follow.
Source: owner (path_provider approved if `getApplicationSupportDirectory()` resolves to app-private internal storage, compatible version, do not silently change the minimum Android version; backup restrictions mandatory together). Current implementation: `android/app/build.gradle.kts` uses `minSdk = flutter.minSdkVersion`; `pubspec.yaml` has `sdk: '>=3.2.0 <4.0.0'`; `path_provider` is not a direct dependency; `pubspec.lock` is NOT in the supplied package.
Known: the effective minimum SDK is whatever the installed Flutter SDK defines (unrecorded here; I believe it was 21 for older Flutter and may be higher in newer releases: UNVERIFIED); the Dart constraint implies Flutter 3.16 or newer; to my knowledge `hive_flutter` already depends on `path_provider`, so a version is likely already resolved (UNVERIFIED without the lock file); to my knowledge `getApplicationSupportDirectory()` maps to the app's internal files directory on Android (UNVERIFIED on a device).
Unknown and needing evidence: the exact Flutter version and minSdk; the resolved `path_provider` and `path_provider_android` versions and their own minSdk/Dart requirements; the supported API levels the owner wants; OEM transfer tools' behaviour.
Platform requirements by API range (general Android behaviour; each must be verified on devices): below 23: `allowBackup=false` is the only available switch (no `fullBackupContent`); 23-30: `allowBackup=false` plus `android:fullBackupContent` exclusions; 31+: `android:dataExtractionRules` with `<cloud-backup>` and `<device-transfer>` exclusions in addition; adb backup and `bmgr` for forced tests; OEM device-to-device tools may not honour every attribute (evidence needed). `getApplicationSupportDirectory()` lives in the backup-eligible files directory, so the rules are what keep it out of backups; a no-backup directory (`getNoBackupFilesDir`) would need native code and is an alternative that adds attack surface.
Options: (a) owner declares supported API levels first, then the version already locked through `hive_flutter` is selected, with `aapt dump badging` before and after to prove the minimum SDK is unchanged; (b) pin the minimum to the Flutter default and record it; (c) raise the minimum (a product decision, explicitly NOT silent); (d) native no-backup directory via a platform channel.
Security: backup exclusions are the control; storage location alone is not. Availability: (c) drops devices. Compatibility: dependency resolution must not alter the SDK constraint.
Recommended (proposal): (a). Reason: it avoids guessing facts that are unknown here. Proceed without? NO for 6D (6B/6C do not touch the platform). Owner approval: YES (levels, version). Dependencies: the lock file, a build, devices. Owner action: provide supported API levels, the `pubspec.lock`, and the Flutter version.
r4.2 note: still needs the actual `pubspec.lock`, Flutter version, minimum SDK and supported API levels from the owner.
r4.2.2 note: the `pubspec.lock`, the Flutter version and the supported Android API levels are still MISSING/UNKNOWN; nothing has been invented to fill them.

### DR-18 Purpose for private-note creation
**OWNER STATUS: PENDING.**
Source: owner Section 17 workflow; P2-ACCESS purposes read/write/delete/convert. Options: use `write` on a reserved id; add `create`. Security: `create` is more explicit but changes P2-ACCESS. Recommended: `write` bound to the reserved id.
Proceed without? 6D no. Approval: YES.

### DR-19 Record type identifiers
**OWNER STATUS: APPROVED WITH CHANGE.**
Owner response: Owner change: note kind 0x01 and manifest kind 0x02 for this design. Journal and LTR record kinds require their own later approval.
Effect in r4.2: Done: no other kind is defined or allocated; any other value is rejected; the quarantine journal (DR-11) and a sealed LTR (DR-14) are blocked on a kind approval; the baseline quarantine has opaque names and no metadata record.

Prior analysis: preserved unchanged in STAGE6-DECISION-REGISTER-r4.1.md (history). It is not repeated here because parts of it (59-byte header, 11-field wording, record kind 0x03, visibility as a header claim) are superseded by the owner response above.

### DR-20 Automatic removal policy
**OWNER STATUS: PENDING.**
Source: owner (best-effort removal only after no retained manifest depends; quarantine for unexpected). Options: (a) automatic unlink of superseded and user-deleted files after retention; (b) quarantine everything. Security: (b) retains more ciphertext.
Recommended: (a). Proceed without? 6C no. Approval: YES.
r4.2.1 note (stays PENDING): the P-NOREPLACE primitive can leave a TEMP-DUPLICATE (a temp name hard-linked to a published final file after a crash between link and unlink). It loses no data when removed, but until DR-20 is decided it is moved to quarantine, not deleted. DR-20 therefore covers three automatic-removal categories: superseded files after retention, user-deleted notes, and TEMP-DUPLICATEs; everything else goes to quarantine.

### DR-21 Media
**OWNER STATUS: PENDING.**
Source: owner (separate review). Options: defer; references only; encrypted app-owned media with a library decision. Recommended: defer; if needed first, references only. Proceed without? Yes (disabled). Approval: YES before 6H.

### DR-22 Rollback claim and any freshness anchor
**OWNER STATUS: PENDING.**
Source: owner (no claim without an independent demonstrated anchor), frozen v3/v5. Options: accept limitation; signed log; external service; hardware counter (needs threat model). Recommended: accept and document; no anchor.
Proceed without? Yes. Approval: YES to the final claim wording (architecture 8).

### DR-23 Phases 6A-6I
**OWNER STATUS: APPROVED as a roadmap only.**
Approved: the phase list 6A-6I as the proposed implementation sequence. NOT approved: implementation of any phase. Each implementation phase requires its own written authorization (or a written approval of a clearly defined group). Phase 6A is recorded COMPLETE as a documentation, source-reconciliation and architecture-review deliverable. Authorized phases today: NONE.
Source: owner instruction; STAGE6-IMPLEMENTATION-ROADMAP. Current implementation: none. Evidence needed before any phase is accepted: STAGE6-TEST-PLAN-ADDENDUM-r4.1, section "Evidence by phase and gate".
Owner approval required for each phase start: YES.

### DR-24 Manifest rewrite cost at capacity
**OWNER STATUS: PENDING.**
Impl: none. Options: accept and measure; shrink caps. Recommended: accept, measure on devices before 6E. Proceed without? Yes. Approval: YES.

### DR-25 Vault JSON parser
**OWNER STATUS: APPROVED.**
Owner response: Approved: a vault-specific strict JSON parser; `strict_json.dart` is left alone.
Effect in r4.2: Specified in the test plan (closed keys, duplicate keys, size/depth bounds).

Analysis retained from r4.1 (history; where it conflicts with the owner response above, the response controls):
Source: `strict_json.dart` (authority-specific). Options: extend it; write a vault-specific strict parser with the same limits. Recommended: vault-specific parser. Proceed without? 6B no. Approval: YES.

### DR-26 Trusted source of the expected key_version  [r4 new]
**OWNER STATUS: APPROVED.**
Owner response: Approved: the expected `key_version` is a compiled constant; a header value must never select key material.
Effect in r4.2: Architecture 3.1.1 (rules R1-R4) stands.

Analysis retained from r4.1 (history; where it conflicts with the owner response above, the response controls):
Source: frozen v5 (keyVersion inert, not in AAD), owner correction 2. Impl: no key version exists in source. Options: (a) compiled constant owned by the session library, header claim must equal it, checked before any key access, never a selector; (b) read it from the manifest or LTR;
(c) include it in the AAD now. Security: (a) makes header-selected versions impossible; (b) lets stored data influence key choice; (c) departs from v5 before rotation exists. Availability: (a) a tampered byte only refuses the record. Compat: rotation later bumps format_version and extends the manifest.
Recommended: (a). Proceed without? 6B no. Approval: YES (security-impacting protocol rule).

### DR-27 NEK scope includes note-vault metadata  [r4 new]
**OWNER STATUS: APPROVED WITH CHANGE.**
Owner response: Owner change: NEK covers note-vault metadata (the manifest). The LTR and the seal counter remain outside this scope unless DR-14 is separately approved and the architecture is explicitly revised.
Effect in r4.2: Done: architecture 5.2 scope rule; the counter and any LTR are plain, non-secret records that use no key; the journal and sync-state are not NEK-covered because their kinds are not approved.

Analysis retained from r4.1 (history; where it conflicts with the owner response above, the response controls):
Source: owner (NEK only for notes). Impl: NEK used by `SessionNoteCipher` for notes. Options: (a) manifest, quarantine journal and per-note sync state are note-vault metadata and are encrypted under NEK; (b) give metadata records a different key (needs a new label: a larger protocol change).
Security: (a) no new key; (b) more separation, more surface. Availability: same. Compat: (b) new HKDF label. Recommended: (a). Reason: they exist only to serve the notes domain and add no other consumer. Proceed without? 6B no. Approval: YES (interpretation of "exclusively").

### DR-28 Per-domain gates  [r4 new]
**OWNER STATUS: APPROVED WITH CHANGE.**
Owner response: Owner change: approve the master switch and independent per-domain gate NAMES AND SEMANTICS only. All gates remain false; no gate implementation or activation is authorized.
Effect in r4.2: Architecture 5.4 now says so; no code is changed.

Analysis retained from r4.1 (history; where it conflicts with the owner response above, the response controls):
Source: owner correction 7; source has one gate `protectedApplicationPersistenceAvailable`. Options: (a) master switch plus one gate per domain (architecture 5.4), independence tested; (b) keep one gate. Security: (b) risks enabling unapproved domains together. Availability: (a) more flags to manage. Compat: none today (all false).
Recommended: (a). Proceed without? 6B yes (names only), 6E no. Approval: YES (gate names and semantics).
r4.2.3 note: the approval covers names and semantics only; it does not authorize implementing or activating any gate, and approval of domain-key separation as a principle does not authorize implementing any domain key (DR-05 remains PENDING).
### DR-29 Memory-lifecycle wording  [r4 new]
**OWNER STATUS: APPROVED.**
Owner response: Approved: memory-lifecycle wording G-M1 to G-M5 and its explicit limitations.
Effect in r4.2: Architecture 13.1 stands.

Analysis retained from r4.1 (history; where it conflicts with the owner response above, the response controls):
Source: owner correction 1; source (best-effort zeroing, D14). Options: (a) guarantees G-M1..G-M5 and the explicit "not guaranteed" list (architecture 13.1) replace every absolute claim; (b) keep stronger wording. Security: (b) would be false. Availability: none. Recommended: (a). Proceed without? Yes. Approval: YES (confirm the wording).

### DR-30 Exact transaction ordering and crash-recovery behaviour
**OWNER STATUS: PENDING.**
Question: approve the 13-step commit ordering (architecture 7.2), the crash-outcome table (7.3) and the recovery algorithm (7.4).
Source: owner correction 3; frozen architecture rollback honesty. Current implementation: none.
Technical questions and where they stand: (1) Does Dart `flush` give durability? Documented to flush to disk; power-loss durability is PLATFORM-DEPENDENT and UNVERIFIED. (2) Directory entry durability after `rename`: Dart has no directory fsync; UNVERIFIED. (3) `File.rename` can replace an existing target on POSIX, so no-clobber is only a mitigation (unique names, single writer, existence check). (4) Read-back after a write goes through the OS cache: it proves logical correctness, not physical durability, so it cannot replace device crash testing. (5) Hive `put` durability and crash recovery for the LTR and counter records: UNVERIFIED. (6) Interaction with DR-14 option (b): one more seal and the same ordering (LTR last). (7) Interaction with DR-09: the reservation precedes every seal. (8) Delete, convert and create variants are specified, not yet tested. (9) The "save uncertain" outcome (read-back error after the commit rename) is handled by running recovery at once and never reporting SAVED.
Options: (a) the 13-step ordering with the LTR last and counter reserved first; (b) LTR first as an intent record (rejected: can leave the LTR ahead after a crash, indistinguishable from rollback); (c) a write-ahead journal file with an explicit commit record: more robust to a torn manifest rename but adds a fifth record type and more recovery states.
Security: (a) keeps the LTR never-ahead property and no overwrite of committed state. Availability: a torn newest manifest becomes RECOVERY_REQUIRED, never a silent fallback. Compatibility: none before data exists.
Recommended (proposal): (a), unchanged from r4, with the explicit rule that its durability claims are limited to what device crash-injection and power-pull testing demonstrate. Reason: simplest ordering with a provable skew property. Proceed without? NO for 6C. Owner approval: YES. Dependencies: DR-09, DR-14, DR-31. Evidence required: injected-crash tests for every 7.3 row and device power-pull/process-kill loops.
r4.2 note: ordering is specified for variant C1 (reference); variants C0 and C2 are in architecture 7.6. Hive durability and flush/rename power-loss durability are NOT assumed. Orphan authentication is architecture 4.2.5. Must be resolved before Phase 6C.
r4.2.1 note (stays PENDING): the ordering now finalizes files with P-NOREPLACE (link, directory sync, unlink; DR-39) in the same directory as the temp file, the commit point is the successful link, recovery R3 never falls back to M(m) when M(m+1) exists but fails, the crash table has link-before-unlink rows, and the counter reservation counts every actual GCM invocation before any encryption (architecture 7.2-7.4). Hive durability, directory-sync durability and power-loss behaviour are not assumed and need device evidence.
r4.2.2 note (stays PENDING): the file-finalization primitive is named P-NOREPLACE to avoid collision with P1-CIPHER; reservation durability (3.6.4) and file/directory synchronization durability are not established and not assumed; first-observation adoption and orphan recovery are never read-path bypasses (4.2.4, 4.2.5); naming-collision handling for a quarantined failed manifest is specified in 7.4 R5.

### DR-31 Seal-counter reset trigger  [r4 new]
**OWNER STATUS: PENDING.**
Source: owner correction 4. Impl: authority creation lives in the master-key production service (a Stage 5 boundary). Options: (a) a one-line hook that restarts the counter where a new MK is established; (b) an authority-record field that survives password change and changes with a new MK, identified in 6B; (c) never reset (counter keeps counting across MKs: conservative but eventually wrong).
Security: (a)/(b) correct; (c) conservative. Availability: (c) could lock writes early after repeated wipes. Compat: (a) touches Stage 5 code. Recommended: (b) if such a field exists, else (a). Proceed without? 6B yes, 6D no. Approval: YES.

### DR-32 Stage 5 integration restrictions
**OWNER STATUS: APPROVED as a principle, WITH CHANGE.**
Approved principle: phases 6B and 6C stay unreachable from production; experimental cryptographic and vault code stays isolated from production application code; production integration cannot occur until the required Stage 5 controls are independently closed with evidence; production persistence gates stay disabled until their own acceptance requirements are satisfied.
Approved change: a written owner disposition of a Stage 5 finding is NOT a substitute for the required security tests, build validation, independent review or device evidence. Accepted residual risk must be explicitly identified, documented and tied to its consequences; a written disposition may record acceptance of a known limitation but must never be represented as evidence that the control was independently verified. Every item is classified as exactly one of: closed with verification evidence | accepted residual risk | deferred requirement | unresolved security dependency | not tested or not verified. No unresolved requirement may be silently reclassified as complete.
Source: owner instruction; STAGE-5-COMPLETION-STATUS (NOT APPROVED). Current implementation: none for Stage 6; the Stage 5 items are in architecture 14.1 with today's classification (none closed-verified, none accepted by the owner).
Effect on the earlier text: the r4 phrase "closed or dispositioned by you in writing" is replaced by "classified per 14.1 with the evidence that classification requires"; an owner disposition can only move an item to ACCEPTED-RESIDUAL-RISK (never to CLOSED-VERIFIED) and does not by itself satisfy a gate that requires evidence.
Proceed without? 6B/6C only as unreachable test-only work, and only once the owner authorizes them; 6D/6E no. Owner approval required: already given (with change). Dependencies: architecture 14.1. Owner action: none beyond future per-item dispositions.
r4.2.1 note: gate eligibility per Stage 5 item is defined in architecture 14.2: for an item a gate requires, only CLOSED-VERIFIED qualifies; ACCEPTED-RESIDUAL-RISK is never gate-eligible for a required item; DEFERRED only for a gate that does not require the item and with a recorded deferral; "closed or dispositioned in writing" appears nowhere in any gate. S5-8 is described as a PROPOSED treatment pending explicit owner risk acceptance, not as already accepted.
r4.2.2 note: S5-8 is a PROPOSED treatment pending explicit owner risk acceptance, not an accepted risk, not a completed control, and satisfies no required Stage 5 gate (architecture 14.2).

### DR-33 Pre-password and public-state NOTE scope
**OWNER STATUS: PENDING (final owner decision outstanding).**
Question: how the intended first-use NOTE experience works before any authority exists, and whether it may persist.
Source: owner instruction 5.3; architecture 15. Current implementation: persistence disabled; quicknote shows a missing-key dialog; public shell routes NOTE to the real screen.
Options: S-A session-only scratch notes in a public in-memory scope; S-B persistent unprotected notes; S-C device-only authority at first launch; S-D require setup before NOTE use (full table in architecture 15.2).
Security: S-A no new key, no plaintext on disk, no bypass; S-B plaintext at rest, contradicts "every note is encrypted at rest"; S-C changes the master-key architecture and Stage 5 session model; S-D fails the product requirement. Availability: S-A loses scratch at process end. Compatibility: S-B/S-C need explicit new decisions and revisions to earlier owner decisions.
The conflict is real: persistent notes before any password cannot be provided under the present architecture without a new security decision.
Recommended (proposal): S-A with honest "temporary, not saved" labelling. Reason: preserves every constraint and the product intent that NOTE is usable. Proceed without? Yes for 6A-6D; NO for production NOTE persistence approval (6E). Owner approval: YES. Dependencies: DR-34, DR-35. Owner action: choose S-A/S-B/S-C/S-D, and state clear-on-background and screen-protection rules for scratch notes.
r4.2 note: final owner decision pending on the scratch-note lifecycle, including whether scratch notes remain accessible after backgrounding or session lock. Recommended direction (not approved): session-only scratch notes, explicitly labelled temporary and not saved.
r4.2.1 note: unchanged and PENDING (not approved).

### DR-34 Scratch-note import into the vault and lifecycle
**OWNER STATUS: PENDING (recommended direction recorded).**
Question: how and when scratch notes become vault notes, and how the lifecycle behaves around setup, interruption and lock.
Source: owner 5.3 questions 4, 7, 8; architecture 15.3. Current implementation: none.
Options: (a) explicit user import after first unlock, per note or all, each as a new normal note with a new id through the vault API, scratch discarded only after a successful commit; (b) automatic import after unlock (rejected: silent persistence of content the user may not want stored); (c) never import (user retypes). Lifecycle options: clear scratch on process end or discard only (recommended; scratch is not protected data), or also on background/lock.
Security: (a) uses the normal token path; (b) writes without consent. Availability: (a) the user must act before closing; loss on process death is inherent. Compatibility: none.
Recommended (proposal): (a), per-note or all at the user's choice, with a notice in the setup-completion dialog. Reason: no silent persistence, no new security path. Proceed without? 6A-6D yes; 6E no. Owner approval: YES. Dependencies: DR-33. Owner action: confirm (a) and the lifecycle choice.
r4.2 note: recommended direction recorded by the owner (not yet approved): explicit user-triggered import only after first unlock, per note or all at once; scratch copies discarded only after their corresponding vault commits succeed; no automatic import.
r4.2.1 note: unchanged and PENDING (not approved).

### DR-35 Product access policy: individual-resource protection
**OWNER STATUS: APPROVED WITH CHANGE.**
Owner response: Owner choice: option (i). All five tabs remain accessible without a blanket password; session-only or non-persistent functionality remains available where specified; protected resources remain individually protected. No plaintext persistence or passwordless device-only authority is authorized.
Effect in r4.2: Architecture 16 records this; the earlier conflict analysis is retained below.

Analysis retained from r4.1 (history; where it conflicts with the owner response above, the response controls):
Question: confirm the per-tab policy table (architecture 16) and decide how TODO, YEAR and CLIP behave when persistence is wanted without a blanket password.
Source: owner 5.4. Current implementation: public shell with five tabs and the complete Settings screen; persistence disabled for all domains.
Conflict: encrypted persistence for TODO/YEAR/CLIP needs a session (a blanket requirement for that data); "accessible without a blanket password" plus persistence needs plaintext persistence (S-B) or a passwordless authority (S-C).
Options: (i) tabs open and usable session-only until a persistence design is approved; (ii) unprotected plaintext persistence for designated unprotected resources (a new security decision and data class); (iii) device-only authority.
Security: (i) none added; (ii) plaintext at rest for those items; (iii) master-key architecture change. Availability: (i) data not saved. Compatibility: (ii)/(iii) revise earlier owner decisions.
Recommended (proposal): (i); keep the table as the standing design requirement and re-check it at every phase acceptance (affects 6D-6H). Proceed without? Yes through 6D. Owner approval: YES. Dependencies: DR-05, DR-33. Owner action: confirm the table and choose (i), (ii) or (iii).
r4.2.3 note: DR-35 option (i) is APPROVED WITH CHANGE and is no longer open. All five tabs remain accessible without blanket authentication; TODO, YEAR and CLIP remain session-only until their respective domain-persistence designs and gates are separately approved; the complete Settings interface is preserved before and after password setup; scratch notes are explicitly temporary and disclosed as lost when the application process ends unless imported into the encrypted vault. DR-33 and DR-34 remain PENDING. The older analysis above is history; where it says an owner decision was needed, the owner response controls.
### DR-36 Reviewed restore of unauthenticatable orphan files (new in r4.2)
**OWNER STATUS: PENDING.**
Question: after a crash, may a user-reviewed procedure ever restore a note file for which no safe expectation can be derived from trusted state (a new note whose id was only in memory, temporary files, other generations)?
Source: owner correction 4 (retain such files in quarantine if no safe recovery expectation exists). Current implementation: none.
Options: (a) never: retain only (default); (b) a user-reviewed first-observation restore: after a fresh verification the file is opened with AAD built from its own header claims, explicitly labelled, and if the AEAD verifies the note is re-committed as a new note.
Security: (b) uses header claims as expectations in a labelled mode; authenticity (NEK) holds but identity/freshness binding does not; a replayed old valid file with an id absent from the manifest would be accepted as new unless it is in the tombstones. Availability: (a) loses a never-committed new note after a crash. Compatibility: none.
Recommended (proposal): (a). Reason: preserves the owner's rule; the lost item was never acknowledged as saved. Proceed without? Yes for 6B; decide before 6C acceptance. Owner approval: YES.
r4.2.1 note: unchanged and PENDING (not approved).

### DR-37 Cross-device nonce policy N1 (new numbering in r4.2.1)
**OWNER STATUS: APPROVED WITH CHANGE (conditional).**
Question: how is the global AES-GCM invocation bound (2^32 per key with random 96-bit nonces) respected when the same MK, hence the same NEK, can exist on several devices?
Source: owner instruction; NIST SP 800-38D. Current implementation: none; `SessionNoteCipher` generates random 12-byte nonces; the NEK is derived identically wherever the MK exists.
Options (r4.2 proposal): N1 one writing device per MK by policy; N2 device-scoped derived keys (new label, architecture change); N3 deterministic device-specific nonces (rejected: rollback or cloning reuses a nonce, catastrophic for GCM); policy-only statements.
Owner response: N1 APPROVED WITH CHANGE. 1 Exactly one designated writing device per MK/NEK for the lifetime of that key. 2 Enforced through device-bound writer authorization, not a user-facing policy or warning. 3 Another device recovering the same MK may be allowed to read but must be unable to write any vault record. 4 Writer authority is not transferred to another device while retaining the same MK/NEK unless a separately reviewed transfer protocol is approved. 5 Lost-device or replacement-device recovery uses a separately approved rekey and vault-migration procedure. 6 GitHub multi-device synchronization remains blocked. The per-device counter is a tripwire only and is not global enforcement or proof of compliance. Before Phase 6E the counter's persistence, crash, restoration and rollback behaviour is documented and every actual GCM invocation, including failed and uncommitted ones, is counted. If device-bound single-writer enforcement cannot be implemented and verified, N1 returns to PENDING and production encryption stays blocked.
Effect in r4.2.1: architecture 3.5, 3.6 (policy, counter rules, arithmetic, COUNTER_UNKNOWN, persistence/crash/restoration/rollback table) and 3.7 (the proposed enforcement mechanism). Phases 6E and 6I are BLOCKED by this decision's enforcement and validation requirements.
Security: a shared symmetric key cannot cryptographically prevent a holder of the MK from encrypting; the enforcement covers unmodified builds on non-compromised devices and detection options; this limit is stated, not hidden. Availability: loss of the writer device means no further writes until DR-41 exists. Compatibility: single-writer for the lifetime of the MK.
Proceed without? 6B yes; 6C yes (pure/test-only); 6E NO; 6I NO. Owner approval required: given (with change) for the policy; the mechanism is DR-38. Dependencies: DR-38, DR-41, DR-17. Owner action: decide DR-38.
r4.2.2 note (conditional approval unchanged): the enforceability analysis (architecture 3.8) shows that under the offline recovery model GLOBAL single-writer exclusivity cannot be cryptographically enforced; it can be enforced only behaviourally, for unmodified builds, by the flow construction (origin rule) and a device-bound key, and only if their assumptions are verified. N1 therefore remains a PRODUCT RESTRICTION, not a demonstrated cryptographic control. The enforcement condition is UNSATISFIED (nothing implemented or verified). Phase 6E and Phase 6I remain BLOCKED. N2 is not adopted and no key-derivation label changes; a device-scoped key architecture needs a separate owner decision (DR-42). Availability consequence stated: after recovery from the phrase alone, no device may write until DR-41 exists.

### DR-38 Device-bound writer authorization mechanism (new in r4.2.1)
**OWNER STATUS: PENDING.** The owner required device-bound enforcement (DR-37) but has not approved a mechanism.
Question: which mechanism makes "exactly one writing device per MK/NEK" enforced rather than advisory?
Source: DR-37; architecture 3.7. Current implementation: none; the authority layer's "created here versus restored here" origin fact is UNVERIFIED in source.
Options: (a) a non-exportable Android Keystore signing key (StrongBox if available, otherwise TEE) created at vault creation on the designated device only, a use-time signing challenge as the write gate before every counter reservation and encryption, the public-key hash `writer_id` recorded immutably in M(1), and writer designation fixed to the device that created the MK; (b) option (a) plus signed manifests so a record from another NEK holder is detected on read (needs a format addition and its own approval); (c) a software gate based only on an origin marker (rejected: not device-bound).
Security: (a) binds write authority to hardware on unmodified builds; it cannot stop a modified app or compromised device that holds the MK (stated limit). (b) adds detection, not prevention. Availability: key loss or invalidation blocks writes until DR-41. Compatibility: `writer_id` adds 79 bytes to the manifest's fixed part (computed); the worst-case manifest stays at 2,040,832 padded bytes (cap 2,097,152).
Recommended (proposal): (a); consider (b) later. Reason: it is the only candidate that is device-bound without new infrastructure. Proceed without? 6B yes if the manifest schema is left open for the field; 6C needs the decision; 6E NO. Owner approval required: YES. Dependencies: S5-12 and the authority origin fact, DR-17 (Keystore by API level), DR-41. If enforcement cannot be implemented and verified, DR-37 returns to PENDING. Owner action: approve a mechanism or choose another.
r4.2.2 note (stays PENDING; not approved): strengthened in architecture 3.7: a hardware assurance policy (StrongBox/TEE only; software and unknown levels fail closed; certificate-chain validation, explicit trusted roots, attested security level, challenge, key properties, application identity, optional boot-state reliance, revocation with a maximum cache age, fail-closed on unverifiable attestation) and a per-operation challenge protocol (fresh single-use challenge bound to writer, store, operation and expected manifest state; expiry; replay rejection; key invalidation; failures before reservation and encryption). LIMITATIONS: a locally verified attestation protects only unmodified flows; the mechanism does not establish global writer exclusivity (3.8) and cannot stop a modified application or compromised device holding the MK. S5-12 must be CLOSED-VERIFIED with actual execution evidence before the mechanism can be approved; it cannot be marked verified from documentation.
r4.2.3 note (stays PENDING): challenge replay protection must survive process termination and restart. An in-memory consumed-challenge registry does not (it is lost at termination); architecture 3.7.2 and 3.7.2a now document a process-incarnation identifier (fresh random value, memory only, signed into every challenge) with the in-memory single-use set, a monotonic-clock expiry and manifest-state binding, and compare persisted logs, persisted sequences, state binding only and expiry only. Operation, writer, store and manifest-state binding are preserved. The mechanism is documented for review and is NOT approved. LIMITATIONS: the verifier is the same local application; a process-memory snapshot restore restores identifier and registry together. DR-38 remains PENDING until (1) the replay mechanism is reviewed and approved, (2) hardware attestation is verified, (3) writer origin is verified (S5-12 CLOSED-VERIFIED by execution), and (4) the applicable device tests pass.
### DR-39 Atomic no-replace finalization primitive (named P-NOREPLACE; called "P1" in r4.2.1)
**OWNER STATUS: APPROVED WITH CHANGE (for implementation planning only).**
Question: how are note and manifest files finalized without any possibility of replacing an existing file?
Source: owner finding on the existence-check-then-rename sequence. Current implementation: none; `File.rename` replaces an existing destination on POSIX; `lib/core/ram_lock.dart` already uses `dart:ffi` and `package:ffi` is a dependency.
Options: A `link()` then `unlink()` through FFI (P-NOREPLACE); B a single-writer assumption with a pre-check (no atomic claim); C native Kotlin `Files.createLink` through a platform channel.
Owner response: option A (P-NOREPLACE, "P1" in r4.2.1) APPROVED WITH CHANGE: use `link()` followed by `unlink()` through FFI as the proposed Android implementation; source and destination on the same filesystem, preferably the same directory for temp and final files; an existing destination fails without replacement; a crash after link creation and before temp-name removal is handled safely; file and directory synchronization requirements are documented; a capability probe verifies actual no-replace behaviour on the supported storage location and device; unsupported behaviour fails closed with NO fallback to `File.rename()`. This approves the primitive for implementation planning, not its implementation or durability claims; platform and filesystem behaviour must be validated on supported Android versions and devices.
Effect in r4.2.1: architecture 6.1, 6.1a, 7.1, 7.2, 7.3; temp files now live in the final file's directory; the old `t/` directory is removed.
Security: closes the check-then-rename race for competing writers; hard-link support in the app-private directory on every supported API level is UNVERIFIED. Availability: an unsupported device cannot enable persistence (fail closed). Compatibility: none before data exists.
Proceed without? 6B yes; 6C: planning only; implementation needs its own authorization. Owner approval required: given (with change). Dependencies: DR-17 (API levels), DR-20 (TEMP-DUPLICATE handling), device tests. Owner action: none now.
r4.2.2 note: this approves the primitive for implementation PLANNING only. It is not implemented and not device-verified; link/unlink/flush/directory-sync durability and hard-link support per API level are UNVERIFIED. Not related to P1-CIPHER (the existing cipher code and tests).

### DR-40 Sealed counter variant C2b (REJECTED / RETIRED; new in r4.2.1)
**OWNER STATUS: REJECTED / RETIRED.**
Question: should the counter record itself be sealed under the NEK (with the LTR) and use a windowed self-reservation?
Source: owner response; r4.2 self-check (simulations showed naive, spare-unit and fixed-slack schemes undercount or inflate; only a windowed scheme with a cushion avoided undercount, at real complexity).
Owner response: do not implement C2b or its windowed self-reservation design. A plain local counter may remain as a diagnostic tripwire, not tamper-resistant and not a rollback defence. A missing or corrupt counter must not silently reset to zero. C1 versus C2a stays pending DR-14; nothing is inferred from retiring C2b. Every actual GCM invocation is counted, including failed, abandoned and uncommitted attempts; reservation precedes encryption; the crash and overcount behaviour is documented.
Effect in r4.2.1: C2b was retired and removed from the variants, the tests and the arithmetic; architecture 3.6 and 7.6.
Proceed without? n/a. Owner approval required: given.
r4.2.2 note: C2b and its windowed self-reservation design are historical, rejected material only; no document presents them as a production option.

### DR-41 Replacement-device and lost-device recovery: rekey and vault migration (new in r4.2.1)
**OWNER STATUS: PENDING; NOT DESIGNED.**
Question: how does a user continue after losing the writing device or replacing it, given that writer authority never transfers while the MK/NEK is retained (DR-37)?
Source: DR-37 items 4 and 5. Current implementation: none.
Options: none designed. The owner requires a separately approved rekey (a new MK and NEK) and vault-migration procedure; it must address data decryptable only with the old key, the old writer's counter, notes in the old vault, and GitHub-held authority state.
Security: the central rule is that the old and the new key never both stay writers. Availability: until it exists, loss of the writer device means the vault cannot be written. Compatibility: touches the Stage 5 master-key architecture.
Recommended (proposal): do not design it inside Stage 6 documentation; open a separate design request after DR-37 and DR-38 are settled. Proceed without? 6B/6C yes; 6E NO. Owner approval required: YES, separately.

### DR-42 Global writer-exclusivity model and the device-scoped key alternative N2 (new in r4.2.2)
**OWNER STATUS: PENDING.** An analysis record, not a decision request to change keys.
Question: given that global single-writer exclusivity cannot be cryptographically enforced under the offline recovery model (architecture 3.8), does the owner (a) keep N1 as a product restriction enforced behaviourally for unmodified builds (DR-37 as approved, conditional), (b) separately consider a different mechanism, or (c) separately consider device-scoped derived keys (N2)?
Source: owner Part 4 of the r4.2.2 instruction; DR-37. Current implementation: none; the NEK is derived identically from the MK on every device holding it.
Options: M1 origin rule plus hardware key (DR-38 as proposed); M2 an authenticated writer-registration record that accompanies recovery (needs a remote or other trusted store; contradicts offline-only recovery); M3 owner-authorized registration or migration (rekey; DR-41); M4 device-scoped derived keys, N2 (new derivation labels and a stable device identity: an architecture change).
Security: M1 gives behavioural exclusivity for unmodified builds only; M2/M3 depend on their stores and the phrase; M4 removes the shared nonce space cryptographically at the cost of an architecture change. Availability: M1 and M3 leave no writer after loss until a rekey exists; M2 needs network; M4 per-device. Compatibility: M4 changes the frozen key architecture (separate owner decision; no label may change otherwise).
Recommended (proposal): none selected; present the comparison. If the owner wants a cryptographic guarantee of single-writer, M4 (or an equivalent separately reviewed architecture) is the only candidate identified. Proceed without? 6B yes (isolated, test-only); 6E NO; 6I NO. Owner approval required: YES for any change. Dependencies: DR-37, DR-38, DR-41, S5-9, S5-12.
