# STAGE 6 - IMPLEMENTATION ROADMAP, REVISION 4.2.3 (controlled phases)

Status: PROPOSAL (r4.2.3; supersedes r4.2.2, r4.2.1 and the original roadmap, both kept unchanged as historical evidence). AUTHORIZED IMPLEMENTATION PHASES: NONE; DR-23 approved this roadmap as a roadmap only and each phase needs its own written authorization. Phase 6E and Phase 6I are BLOCKED pending enforcement and validation of the nonce policy (DR-37, DR-38). Nothing here authorizes any phase, test execution, source change or gate change. P1-CIPHER/P2-ACCESS denote the existing cipher and access code; P-NOREPLACE is the DR-39 primitive.
Stage 5 is NOT approved; its open items are prerequisites (architecture 14). File names below are EXPECTED, not decided.
Common rules for every phase: no application behaviour change outside the phase scope; both persistence gates stay false until the phase says otherwise; no plaintext storage workaround; no new key label or reused key without a written approval;
every phase records the SHA-256 of its source snapshot and real command results; historical documents are preserved.

## Phase 6A - Architecture and contract approval
Scope: owner reviews ROCEN-STAGE6-ARCHITECTURE-r3, the decision register, threat model and plan; answers decisions; supplies or reconstructs missing D-decisions (DR-01).
Dependencies: none. Files expected to change: documentation only. Security prerequisites: none. Tests: none. Acceptance: written owner approval of the decisions marked "Proceed without? No" for 6B (DR-02, 03, 12, 19, 25).
Rollback: discard documents. Gate condition: none (no code).

## Phase 6B - Envelope and AAD primitives (pure, no I/O)
Scope: header model, strict parser, canonical AAD encoder (new dedicated class), per-kind limits in the cipher path, vault strict-JSON parser, first-sync trust contract types (expectation object, "first observation" flag), typed errors.
Dependencies: 6A; P1-CIPHER and P2-ACCESS baselined (analyzer and tests executed on the exact snapshot).
Files expected: new `lib/core/note_envelope.dart`, `lib/core/note_aad_encoder.dart`, `lib/core/note_vault_json.dart` (names tentative); changes to `session_note_cipher.dart` (kind-aware limit; the 1 MiB note limit must not rise); tests `note_envelope_test.dart`, `note_aad_vectors_test.dart`, `note_limits_test.dart`; the no-logging static test already covers new `note_*` files.
Security prerequisites: STAGE6-TEST plan vectors 1.1-1.4 written first; Stage 5 items affecting the session library at least executed once.
Tests: T-AAD complete. Acceptance: G-6B. Rollback: revert the new files; no data exists. Gate: all gates false.

## Phase 6C - Manifest, file store, crash recovery, quarantine
Scope: vault file store over an injected directory abstraction (temporary directories in tests), manifest model and chain, an anchor/Local Trust Record ONLY if DR-14 approves one (variants C0 [INELIGIBLE FOR PRODUCTION PERSISTENCE], C1, C2a; C2b is retired), the commit protocol with the no-replace link primitive P-NOREPLACE (DR-39, approved for planning) and read-back, the recovery state machine (R3 never falls back when M(m+1) exists but fails; an empty M(1) with no anchor is never auto-completed), quarantine (opaque names), retention, limits and free-space checks, a plain diagnostic invocation counter if DR-09 approves one (every actual GCM invocation counted, reservation before encryption, COUNTER_UNKNOWN never reset to zero; overcount-only crash behaviour only where reservation durability is demonstrated, otherwise the vault fails closed); a quarantine journal only if DR-11 and DR-19 approve a record kind.
Dependencies: 6B approved and passing; DR-09, DR-14 and DR-30 resolved first; DR-06/07/08/11/16/20/24/36 answered; the 6C implementation of P-NOREPLACE needs its own authorization. Files expected: `note_vault_store.dart`, `note_vault_manifest.dart`, `note_vault_recovery.dart`, `note_vault_finalize.dart` (FFI link/unlink/sync and the probe) and, only if approved, an anchor file; tests T-MANIFEST, T-CRASH (incl. T-R3), T-FIRSTOBS, T-RECOVERY, T-LIMITS, T-CONC, T-NOREPLACE, T-COUNTER (if approved), T-VARIANT.
Security prerequisites: none touching the app UI; the store is not reachable from production code. Acceptance: G-6C; durability claims limited to device-test evidence.
Rollback: delete the unreferenced store code; no user data exists (gate off). Gate: false.

## Phase 6D - Vault, authorization integration, platform prerequisites
Scope: the vault as the ONLY production caller of the cipher (inside the session-security library), reservation + step-up + grant workflow, boundary checks after every await and immediately before each no-replace finalization (new test-only pause points added to the existing checkpoint mechanism without weakening normal-build isolation), lock behaviour, plaintext lifetime;
Android prerequisites: `allowBackup=false`, legacy backup rules, Android 12+ cloud and device-transfer exclusions, declared supported API levels, `path_provider` direct dependency without changing the minimum SDK; FLAG_SECURE coverage design for note screens.
Dependencies: 6C; DR-15, 17, 18. Files expected: vault file inside the session library, `AndroidManifest.xml`, new `res/xml` rules, `pubspec.yaml`; tests T-AUTH, T-STATIC, T-LOG, T-KEYOWN, T-BACKUP, T-FLAG.
Security prerequisites: the Stage 5 items required by G-6D must each be CLOSED-VERIFIED with evidence (S5-1, S5-3, S5-4, S5-5, S5-6, S5-10, S5-11, S5-12, S5-14; architecture 14.2); an owner acceptance of residual risk is NOT verification evidence and never satisfies these items; the owner already ruled that the root-check null path and the logging guard are NOT risk-accepted; analyzer, focused tests, normal-build isolation and full suite executed on the exact snapshot; release build run; device evidence for backup rules and FLAG_SECURE; the writer gate design (DR-38) decided. Acceptance: G-6D. Rollback: revert the vault integration; manifest/backups rules stay (they are independent hardening). Gate: false.

## Phase 6E - Production private and normal note persistence
Scope: connect the NOTE feature to the vault (opaque private rows, step-up UI, screen protection on every plaintext screen, normal-note title window, honest save/failure states), then flip the note persistence gate.
Dependencies: 6D complete; independent security review; the owner's explicit written approval; N1 (DR-37) with device-bound single-writer enforcement IMPLEMENTED AND VERIFIED on devices (if it cannot be, N1 returns to PENDING and 6E stays blocked); the counter's persistence, crash, restoration and rollback behaviour documented and verified; S5-2, S5-7 and S5-13 CLOSED-VERIFIED. 6E is BLOCKED until then. Files expected: `quicknote.dart`, providers, `database.dart` gate (only here), UI tests.
Tests: all groups; full serial suite; release build; device checks. Acceptance: G-6E. Rollback: gate back to false, vault left intact (data stays encrypted and untouched). Gate condition: G-6E only.
"Saved" is shown only after the manifest commit and read-back (7.2 step 12); no "private note protected" claim without every test and review.

## Phase 6F - Key and format design for TODO, CLIP (records), YEAR events, ideas
Scope: design only: per-domain key plan (DR-05 option A recommended), record schemas, AAD contexts (new context strings need approval), limits, recovery. No code. Dependencies: 6A, DR-05. Output: a reviewed design per domain. Acceptance: owner approval per domain. Gate: none.

## Phase 6G - Persistence for each other domain (one at a time)
Scope: implement a domain on the same envelope/vault abstractions with its approved key; tests as in the plan (cryptography, persistence, authorization, leakage). Dependencies: 6F approved for that domain, 6E stable. Each domain has its own gate; none is enabled by another domain's success.

## Phase 6H - Media
Scope: only after a separate media design is approved (references-only vs app-owned encrypted media, streaming AEAD library decision, thumbnails, playback temp-file policy, cleanup on lock/background, crash residual statement, backup exclusion). Gate: media gate, separate.

## Phase 6I - GitHub note sync (separate track)
Scope: DR-10 scope (S1 re-seal with a distinct sync context recommended), first-sync trust categorization applied to remote notes, per-note sync state record, conflict handling, remote deletion rules, redirect-host validation and backup SPKI pin tracked as their own findings (N-1, N-2, N-3), no GitHub contact for local-only accounts.
Dependencies: 6E; separate approval. BLOCKED: GitHub multi-device synchronization stays blocked under N1 (DR-37) until a nonce-policy successor, a reviewed writer-transfer protocol and the rekey/migration procedure (DR-41) are approved. Gate: sync gate.

## Phase 6B readiness (documentation only; Phase 6B is NOT authorized)
Phase 6B may eventually be considered as an isolated, test-only phase (envelope and AAD primitives), unreachable from production code, gates false. The owner decides separately, after reviewing this package. Required inputs and their status (architecture 17): exact source snapshot (the corrected 124-file application-source manifest, generated Gradle caches excluded; manifest only, not independently verified; the original 145-file manifest is preserved as history); `pubspec.lock` MISSING; Flutter version UNKNOWN; minimum Android SDK declared as `flutter.minSdkVersion` (numeric value UNKNOWN); supported API levels UNDECIDED; dependency versions (constraints only); baseline commands PROPOSED and NOT AUTHORIZED TO RUN; baseline acceptance criteria PROPOSED; the exact Stage 5 session-security tests (candidate list, owner to confirm); source hashes (manifest, same caveat); execution results NONE. The baseline includes the existing P1-CIPHER tests, the existing P2-ACCESS tests and the applicable Stage 5 tests. If baseline tests must be executed first, a separate written authorization is required. DR-38 and the 6C decisions need not be approved for an isolated 6B, but the manifest schema stays open for `writer_id`. 6B code must not be reachable from production code and must not enable any persistence gate.

## Cross-phase blocker list (before 6E; priorities)
BLOCKER-0: no execution evidence for P1-CIPHER/P2-ACCESS and the rest (analyzer, tests, isolation, full suite, release build, devices); Android backup rules and verification; supported API levels declared; FLAG_SECURE on every plaintext screen with device evidence; the Stage 5 items of architecture 14.2 each CLOSED-VERIFIED where a gate requires them (activation readiness trust boundary, SettingsScreen lifecycle tests, the 80 historical failures re-examined, ProGuard rules 0 bytes, recovery/association semantics); owner decisions for 6B-6D; independent review; N1 enforcement (DR-37/DR-38) implemented and verified; the no-replace primitive verified on devices (probe, no fallback).
BLOCKER-1 (not risk-acceptable per the owner): root-check null path (source fix present, unverified); no-logging guarantees (static guard written, unrun; runtime tests pending). The crypto-isolate plaintext finding stays open for the password/wrap path (notes do not use that isolate).
BLOCKER-2: password-policy documentation contradiction (D-1); Hive settings box unencrypted for non-note data (S5-8: a PROPOSED treatment pending explicit owner risk acceptance, not accepted); biometric option; SECURITY.md.

## r4.2.3 changes to this roadmap (r4.2.2, r4.2.1 and the original preserved unchanged)
Manifest scope corrected (application source only, generated caches excluded, 124 files); DR-38 replay protection across restart documented (6D evidence includes ATT-19/ATT-20); DR-35 option (i) is the product access policy (five tabs accessible, TODO/YEAR/CLIP session-only until their designs and gates are separately approved); approval of domain-key separation and gate names/semantics authorizes no implementation or activation. No phase is authorized.

## r4.2.2 changes to this roadmap (history)
Terminology (P1-CIPHER, P2-ACCESS, P-NOREPLACE, BLOCKER-0/1/2); C0 production-ineligible; counter durability condition; Phase 6B readiness section; 6D/6E evidence additions (ATT, MDV, CNT-09/10); 6E and 6I blocks restated. No phase is authorized.

## r4.2.1 changes to this roadmap (history)
6C scope: anchor/counter/journal conditional on DR-14/DR-09/DR-11/DR-19 (C2b retired); P-NOREPLACE; R3 and empty-M(1) rules; temp files in the final directory. 6D: Stage 5 wording replaced by CLOSED-VERIFIED requirements; "each rename" replaced by "each no-replace finalization"; writer gate decision. 6E and 6I: blocked as above. Blocker list: S5-12 and the nonce-policy enforcement added; S5-8 reworded.
