# ROCEN STAGE 6 - ARCHITECTURE, REVISION 4.2.3 (r4.2.2 corrected: DR-38 replay protection across restart, source-manifest scope, DR-35 wording)

STATUS LABELS used in every Stage 6 document: PROPOSAL = written, not approved | APPROVED = owner said so in writing (quoted source given) | IMPLEMENTED = present in source | VERIFIED = executed with evidence | BLOCKED = cannot proceed until a named dependency is closed | UNRESOLVED = a decision or fact still open | LIMITATION = an explicit statement of what a design does not do.
Nothing in Stage 6 is IMPLEMENTED or VERIFIED: no analyzer, test, build or device run exists for any part of this snapshot (no Flutter SDK was available, and none was authorized).
AUTHORIZATION BOUNDARY: AUTHORIZED IMPLEMENTATION PHASES: NONE. This revision is documentation-only: no application source, test, dependency, lockfile, cryptographic implementation, authorization code or persistence gate was modified; no analyzer, test, build, script or device check was run; `protectedApplicationPersistenceAvailable = false` and untouched. Phase 6B, 6C and later are NOT started. Phase 6E and Phase 6I are BLOCKED. A required technical fact that cannot be established from available evidence is marked UNKNOWN, UNVERIFIED, BLOCKED or PENDING in this document, never invented.
Preservation: r4.2.2 (including its ZIP, digest `1916c3ed...0ea1`, and its source manifest of 145 files with digest `a23337d7...c22`), r4.2.1, r4.2, r4.1, r4 and r3 of this document are kept unchanged as historical evidence. Companion r4.2.3 documents (the ten-file package): this architecture, STAGE6-DECISION-REGISTER-r4.2.3, STAGE6-THREAT-MODEL-r4.2.3, STAGE6-TEST-AND-ACCEPTANCE-PLAN-r4.2.3, STAGE6-TEST-PLAN-ADDENDUM-r4.2.3, STAGE6-IMPLEMENTATION-ROADMAP-r4.2.3, STAGE6-SOURCE-RECONCILIATION-r4.2.3, STAGE6-DOCUMENTATION-CHANGELOG (extended), STAGE6-6A-COMPLETION-AND-DECISION-STATUS-REPORT-r4.2.3, STAGE6-6A-SOURCE-SNAPSHOT.txt (corrected manifest). The correction report STAGE6-r4.2.2-CORRECTION-REPORT.md accompanies the package as a separate file (its file name was fixed by the owner's instruction; it covers the r4.2.2 corrections and the follow-up corrections that produced r4.2.3).

## Glossary: names used to avoid ambiguous shorthand (introduced in r4.2.2)
- P1-CIPHER: the existing `SessionNoteCipher` code and its existing tests. P2-ACCESS: the existing `SessionNoteAccess` code and its tests.
- P-NOREPLACE: the DR-39 proposed no-replace file-finalization primitive (`link()` then `unlink()` through FFI). In r4.2.1 and earlier this was called "P1"; that shorthand is retired because it collides with P1-CIPHER and with the priority tiers.
- Blocker tiers: BLOCKER-0 (hard), BLOCKER-1, BLOCKER-2 (formerly written P0/P1/P2 in the blocker lists).
- C0, C1, C2a: anchor/counter variants (7.6); C2b is REJECTED / RETIRED.
- Manifest/anchor terms: M(k) a committed manifest generation; LTR/anchor the local trust record where one is approved.

## Design status index (what each major element is, today)
| Element | Status label | Note |
|---|---|---|
| AAD contract (12 components, 128 bytes), 58-byte header, record kinds 0x01/0x02, expected-value mapping | APPROVED WITH CHANGE (DR-03, 12, 19); not implemented, not verified | vectors computed by script only |
| Key hierarchy, NEK notes-only, TEK token-only, expected key_version constant | APPROVED (DR-26, DR-27 with change); existing derivation IMPLEMENTED in source; vault use not implemented | no label change |
| N1 single designated writer | APPROVED WITH CHANGE, CONDITIONAL (DR-37); enforcement UNIMPLEMENTED and UNVERIFIED; LIMITATION: not a demonstrated cryptographic control | 3.6.1, 3.8; 6E BLOCKED |
| Device-bound writer authorization (hardware key, attestation, challenge) | PROPOSAL, pending (DR-38) | 3.7 |
| Counter | PROPOSAL (variants C1/C2a pending DR-09/DR-14); diagnostic tripwire only; durability UNVERIFIED | 3.6 |
| C0 | PROPOSAL; INELIGIBLE FOR PRODUCTION PERSISTENCE under the current design | 7.6 |
| C2b | REJECTED / RETIRED (DR-40) | historical only |
| P-NOREPLACE (`link()`+`unlink()` via FFI) | APPROVED WITH CHANGE for implementation planning only (DR-39); not implemented, not device-verified | 6.1a |
| Commit ordering and recovery state machine | PROPOSAL (DR-30 pending); the R3 rule and first-observation rules are carried as owner-accepted direction | 7.2-7.4 |
| Stage 5 classification and gate eligibility | APPROVED WITH CHANGE (DR-32); every item classified once; none CLOSED-VERIFIED | 14 |
| Phase 6B | NOT AUTHORIZED; readiness inputs listed with their status | 17 |
| Phases 6C-6I | NOT AUTHORIZED; 6E and 6I BLOCKED | roadmap |

## Owner decision status (owner responses through the r4.2.1 instruction)
| Decision | Owner status |
|---|---|
| DR-02, DR-25, DR-26, DR-29 | APPROVED |
| DR-23 phase roadmap | APPROVED as a roadmap only |
| DR-03, DR-12 (Option B), DR-19, DR-27, DR-28 (names/semantics only), DR-32, DR-35 (option i) | APPROVED WITH CHANGE (as recorded in r4.2) |
| DR-37 cross-device nonce policy N1 | APPROVED WITH CHANGE: exactly one designated writing device per MK/NEK for the lifetime of that key; enforced by DEVICE-BOUND writer authorization, not a policy or warning; another device recovering the same MK may be allowed to read but must be unable to write any vault record; writer authority never transfers to another device while keeping the same MK/NEK unless a separately reviewed transfer protocol is approved; lost-device or replacement-device recovery uses a separately approved rekey and vault-migration procedure; GitHub multi-device sync stays blocked; the per-device counter is a tripwire only and is never described as global enforcement or proof of compliance with the GCM invocation limit; before Phase 6E the counter's persistence, crash, restoration and rollback behaviour is documented and every actual GCM encryption invocation, including failed and uncommitted ones, is counted; if device-bound single-writer enforcement cannot be implemented and verified, N1 returns to PENDING and production encryption stays blocked |
| DR-39 atomic no-replace primitive (P-NOREPLACE; called "P1" in r4.2.1) | APPROVED WITH CHANGE: `link()` then `unlink()` through FFI as the proposed Android implementation; same filesystem, temp and final preferably in the same directory; an existing destination fails without replacement; a crash after link creation and before removing the temporary name is handled; file and directory synchronization requirements are documented; a capability probe verifies actual no-replace behaviour on the storage location and device; unsupported behaviour fails closed and there is NO fallback to `File.rename()`. This approves the primitive for implementation PLANNING only, not its implementation or durability claims |
| DR-40 sealed counter variant C2b | REJECTED / RETIRED. A plain local counter may remain as a diagnostic tripwire; it is not tamper-resistant and is not a rollback defence. A missing or corrupt counter never silently resets to zero. Every actual GCM invocation is counted, including failed, abandoned and uncommitted attempts; reservation precedes encryption. C1 versus C2a stays pending DR-14; nothing is inferred from C2b's retirement |
| DR-42 global writer-exclusivity model and the N2 alternative (new in r4.2.2) | PENDING: an analysis, not a decision; any device-scoped key architecture needs a separate owner decision |
| DR-38 device-bound writer authorization mechanism (new) | PENDING: the owner required device-bound enforcement but has not approved a specific mechanism; a mechanism is proposed in 3.7 |
| DR-41 replacement-device rekey and vault migration (new) | PENDING and NOT designed: needs its own separately reviewed protocol |
| DR-09, DR-14, DR-30, DR-33, DR-34, DR-36, DR-17 and all other decisions | PENDING |

## 0A. What changed from r4.2 (kept for history; r4.2.2 changes are in 0C)
| # | Owner finding or decision | Where handled |
|---|---|---|
| 1 | R3 must not fall back to M(m) when M(m+1) exists but fails | 7.4 (R3 rewritten), 7.3, test plan |
| 2 | Remove the empty-M(1) LTR auto-completion; explain why a genuine interrupted creation cannot be told from a rollback | 4.2.3, 4.2.4, 7.2, 7.4, 4.5 |
| 3 | Global GCM nonce budget versus a per-device counter; N1 approved with change | 3.5, 3.6, 3.7 |
| 4 | Counter and variant seal arithmetic; C2b retired; counting rules; no silent reset | 3.6, 7.2, 7.6 |
| 5 | Atomic no-overwrite: P-NOREPLACE (`link()`+`unlink()` via FFI; called "P1" in r4.2.1), probe, fail closed | 6.1, 6.1a, 7.1, 7.2, 7.3 |
| 6 | DR-32 consistency: gate-eligible classifications; no "dispositioned in writing" alternative; S5-8 reworded | 14, 14.1, plan G-6D, roadmap |
| 7 | Required tests | test plan r4.2.1, addendum r4.2.1 |
| 8 | Complete ten-file package with a matching source snapshot manifest | report r4.2.1, snapshot file |
r4.2 and r4 changes (Option B header, expected-value mapping, first observation, orphan authentication, Stage 5 classification) are carried forward. D1-D15 and Appendix 50 remain absent; nothing is reconciled against them.
Unresolved inputs (dependencies, not guesses): `pubspec.lock` is absent; the Flutter version and the supported Android API levels are unknown (DR-17).

## 0D. What changed from r4.2.2 (documentation only; PROPOSAL)
| # | Owner requirement | Where handled |
|---|---|---|
| 1 | DR-38 challenge replay protection must survive process termination and restart: process-incarnation binding and alternatives reviewed; operation, writer, store and manifest-state binding preserved; DR-38 stays PENDING | 3.7.2, 3.7.2a, 3.7.3 |
| 2 | Source manifest: application source/configuration separated from generated Android build caches; generated Gradle caches and build outputs excluded; corrected count and digest; the original r4.2.2 manifest and digest preserved as history | 17, 18, snapshot file |
| 3 | DR-35 wording corrected: no "until DR-35 is decided"; five tabs accessible; TODO/YEAR/CLIP session-only until separately approved; complete Settings; scratch notes explicitly temporary; DR-33/DR-34 pending | 16, 15 |
| 4 | Pending-decision consistency: DR-36, DR-42, DR-17 and all other undecided decisions stay PENDING; approval of domain-key separation and gate names/semantics does not authorize implementation or activation | 5.4, 0, register |
| 5 | Correction report STAGE6-r4.2.2-CORRECTION-REPORT.md | separate file |
Unchanged: every owner approval, every pending decision, AUTHORIZED IMPLEMENTATION PHASES: NONE, `protectedApplicationPersistenceAvailable = false`. Revision naming: the corrected package is labelled r4.2.3 so that the original r4.2.2 package, its manifest and its digest remain intact as historical evidence.

## 0C. What changed from r4.2.1 (kept for history) (documentation only; PROPOSAL)
| # | Required correction | Where handled |
|---|---|---|
| 1 | Counter durability: overcount-only is conditional on durable reservation; failure classes; reservation protocol; uncertain state fails closed | 3.6.4, 3.6.5, 3.6.6 |
| 2 | Retry accounting: reservation before every new actual GCM invocation; recommit of existing ciphertext is not an invocation; no refunds | 3.6.3 |
| 3 | Counter is a diagnostic tripwire only; C1/C2a limits | 3.6.2, 7.6 |
| 4 | N1 enforceability: the offline recovery model, ten questions answered, mechanisms compared, honest limitation | 3.8 |
| 5 | DR-38 strengthened: hardware assurance policy with attestation, per-operation challenge protocol, limits | 3.7 |
| 6 | C0 production-ineligible; C2b retired; terminology (P1-CIPHER, P-NOREPLACE) | 7.6, glossary |
| 7 | Recovery, first observation, orphan recovery: no read-path bypass; naming-collision handling | 4.2.4, 4.2.5, 7.4 |
| 8 | Stage 5 classification and S5-8 clarification | 14.1, 14.2 |
| 9 | Phase 6B readiness inputs and baseline | 17 |
| 10 | Source snapshot identity and manifest scope | 18 and the snapshot file |
Unchanged owner approvals are preserved exactly (see the owner decision status table). Pending decisions stay pending: DR-09, DR-14, DR-30, DR-33, DR-34, DR-36, DR-38, DR-42 and every other previously undecided decision.

## 0B. The eight r4 corrections (carried forward; see r4.1/r4 for their original table)
| # | Owner correction | Handled in |
|---|---|---|
| 1 | No absolute zeroization claims; realistic Dart memory-lifecycle guarantees | 13.1 (and every former "zero plaintext" wording in all documents) |
| 2 | Trusted source of the expected `key_version`; reject header-selected versions | 3.1.1, 3.3, 4.2 |
| 3 | Exact manifest/LTR transaction ordering and every crash outcome | 7.2, 7.3, 7.4, A.2 |
| 4 | Purpose, lifetime, persistence and reset of the 2^31 seal counter | 3.6 |
| 5 | Reconcile final envelope/AAD with the original architecture and any D1-D15/Appendix 50 | STAGE6-SOURCE-RECONCILIATION-r4 (section 3 mapping), 3.3, 4 |
| 6 | NEK only for notes, TEK only for the GitHub token | 5.2, 5.4 (and decision DR-27 on note-vault metadata) |
| 7 | Separate key designs and gates for TODO, CLIP, YEAR, media | 5.3, 5.4, roadmap 6F-6H |
| 8 | Stage 5 prerequisites explicit; no production persistence through unresolved Stage 5 boundaries | 14 (dependency register and integration rule) |
D1-D15 and Appendix 50: searched again (no new upload; the only upload is still Rocen.zip). They do not exist in the library. The owner states no such
document exists. Nothing is claimed reconciled with them.

## 0. Executive summary (carried from r3, updated)
1. The original, frozen master-key architecture (CRYPTO-ARCHITECTURE-FIXING.md, v6) defines Stage 6 as: self-describing Envelope v2,
   AAD built ONLY from locally trusted state, first-sync trust categorization, `keyVersion` kept inert, `formatVersion` and
   `algorithmId` authenticated. The later file-vault proposals (r1/r2 and my interim drafts) added local storage, an encrypted
   manifest, per-note authorization and crash recovery. This revision makes those one design: the envelope and the AAD/trust rules
   are the foundation (6B); storage, manifest and recovery sit on top (6C); authorization and lifecycle integrate (6D); only then
   persistence is enabled (6E). Other domains, media and GitHub note sync are separate later phases (6F-6I).
2. Two corrections to premises: (a) the original architecture's FINAL title decision is "encrypt titles" (v2 reversed v1; v3 confirmed
   it), not "visible but authenticated"; (b) the original rule "never trust stored AAD/generation as the security identity" means my
   interim drafts were wrong to build AAD from header bytes; AAD must be built from trusted expectations (section 4).
3. D1-D15 and Appendix 50 do not exist anywhere in the supplied library (searched every file, including backups). Nothing here is
   claimed reconciled with them. The owner states there is no such document, so the owner's written messages are the controlling
   source for note-specific decisions (listed in STAGE6-SOURCE-RECONCILIATION-r4).
4. Honest rollback claim (section 8): individual-file tampering, swapping and single-file reverts are detectable; a whole-store
   restore (files plus local state) is NOT detectable and is NOT claimed to be.
5. Stage 5 is NOT approved (STAGE-5-COMPLETION-STATUS-2026-10-18.md, "STAGE 5 STATUS: NOT APPROVED"). Its open items are
   prerequisites, not assumptions (section 14).
6. Capacity trap found while validating: adding a per-entry sync-trust field to the manifest pushes the worst-case 10,000-entry
   manifest to 2,100,224 bytes, over the 2 MiB cap. Manifest v1 therefore stays lean (section 6.3).

## 1. Authority
See STAGE6-SOURCE-RECONCILIATION.md for the precedence register and every conflict with its resolution. In short: the frozen
architecture (latest statement per topic) controls cryptography; the owner's written messages control note-specific choices; the
source and tests are evidence of what exists, not of what is approved; my proposals are PROPOSAL.

## 2. Scope and phases
Stage 6 = "Envelope v2 + trusted AAD + first-sync trust categorization" (original definition) + "encrypted local note vault with
encrypted manifest, authorization, recovery" (owner D13). It does not include Stage 5 session-security work.
| Phase | Content | Gate |
|---|---|---|
| 6A | This architecture + decisions approved by the owner | no code |
| 6B | Envelope format, AAD encoder, parser, per-kind limits, first-sync trust contract (pure functions, no I/O) | gates off |
| 6C | File store, encrypted manifest, commit protocol, quarantine, recovery state machine (temp-directory tests only) | gates off |
| 6D | Vault authorization (P2-ACCESS grants), lock behaviour, Android backup prerequisite, screen-protection coverage | gates off |
| 6E | Enable private and normal note persistence in the NOTE feature | first gate flip, after all acceptance criteria |
| 6F | Key and format design for TODO, CLIP, YEAR, ideas (design and owner approval only) | none |
| 6G | Persistence for each of those domains, one at a time | per-domain gate |
| 6H | Media (own threat model, library decision) | media gate |
| 6I | GitHub note sync: remote envelope scope, first-sync handling, conflicts (separate track) | sync gate |
Stage 6 is not "done" when notes work. 6F-6I remain open until separately approved and verified.

## 3. Envelope v2 (naming: see 3.1)
### 3.1 Naming and versions
- "Envelope v2" is the architecture's design name. The `v2` in labels such as `rocen:v2:notes` is the master-key PROTOCOL generation
  (v1 = the legacy password-derived design that clean cutover removed). The wire `format_version` of the first shipped vault
  envelope is `0x01`. The owner-stated AEAD context string is `rocen:note-envelope:v1` (APPROVED, owner message). These three
  "v" numbers are independent; DR-02 asks the owner to confirm the mapping.
- `format_version` = structure and encoding of the envelope bytes and of the AAD. `key_version` = which generation of key material
  encrypted it. They must stay separate because they change for different reasons: a new field layout or AAD encoding changes
  `format_version` (old parsers must refuse); a key rotation changes only `key_version` (the parser and the AAD encoding are the
  same, only the key selection changes). Conflating them would force a format break on every rotation, or hide a key change
  inside a format change. Rotation support without redesign: the byte already exists; today it is always 1, never branched on, and
  EXCLUDED from AAD (frozen architecture v5). When rotation is built, the same change introduces AAD binding and trust handling for
  it and bumps `format_version` (because the AAD encoding changes). Rotation is NOT part of this proposal.
### 3.1.1 Trusted source of the expected `key_version` (r4 correction 2)
- The EXPECTED key_version for the NEK is a compile-time constant (`1`) owned by the session-security library next to the key-ownership code; it is the
  "approved key-ownership state" of today, in which exactly one NEK generation exists per MK (no rotation is built). It is NOT read from the file header,
  the file name, the manifest, the Local Trust Record, Hive, GitHub or any other storage.
- The header `key_version` byte is an UNTRUSTED CLAIM. Rules: (R1) it is parsed as one byte and nothing else; (R2) it is compared with the expected constant
  BEFORE any NEK lease, AEAD call or other key-material access; (R3) any other value fails with `UnsupportedKeyVersion`, with no decryption attempt, no fallback
  to another key, no "try the other version", and the file preserved (a referenced file becomes UNREADABLE; an unreferenced file is quarantined, never deleted);
  (R4) it is never used as an index, selector or branch condition anywhere: the only permitted use is one equality check against the constant (a static test forbids
  any other use of the identifier). Header-selected key versions are therefore impossible by construction.
- Because key_version is outside the AAD (frozen architecture v5), an attacker who edits it can only turn a record into a refused record (an availability effect equal to
  deleting the file); it cannot cause decryption under a different key, because only one key exists. `format_version`, `algorithm_id` and `key_purpose` follow the same
  rule (header claim versus compiled expectation) and, unlike key_version, are authenticated in the AAD.
- Future rotation (NOT part of Stage 6, stated so the design does not foreclose it): the expected version would come from trusted key-ownership state (the authority's
  key-generation record, protected by the MK wrapper chain) and, per note during re-encryption, from the committed manifest entry; the same future change must bump
  `format_version`, add key_version to the AAD and to the manifest schema (recomputing the capacity table, 6.3), and extend the tests. Until then no code may read a
  key version from stored data.

### 3.2 Header layout (58 bytes, big-endian), then nonce, ciphertext, tag  [DR-03/DR-12 Option B, DR-19]
```
off len field          value
0   8   magic          "ROCENVL1"
8   1   format_version 0x01
9   1   key_version    0x01 (inert; never branched on; not in AAD)
10  1   algorithm_id   0x01 = AES-256-GCM (only defined value)
11  1   key_purpose    0x01 = NEK (label rocen:v2:notes). Identifier only, no key material
12  1   record_kind    0x01 note | 0x02 manifest. No other value is defined and any other value is rejected.
                       Journal and LTR kinds are NOT allocated; each needs its own later owner approval.
13  1   reserved       0x00
14  16  store_id       random 128-bit (section 4.4)
30  16  note_id        random 128-bit; 16 zero bytes for a manifest
46  8   generation     u64, starts at 1
54  4   padded_len     u32, multiple of 1024
58  12  nonce          fresh random per seal (Random.secure(), source-verified in SessionNoteCipher)
70  padded_len  ciphertext
70+padded_len 16 tag   GCM tag, never truncated
```
`visibility` is NOT serialized. It is a component of the AAD (C6) and is supplied only from trusted state (4.2). File length must equal 58 + 12 + padded_len + 16 = 86 + padded_len. padded_len ranges: note 1,024..1,048,576; manifest 2,097,152 maximum (1,024 minimum).
### 3.3 Field-by-field reconciliation (final design)
Columns: Req = required | Enc = encrypted | Auth = bound into AAD | Pub = readable on disk | Src = authoritative source at decrypt time | Immutable | Validation and failure | Interop | Bump = needs `format_version` increment if changed
| Field | Req | Enc | Auth | Pub | Src | Immut | Validation / on absent, malformed, unknown, inconsistent | Interop | Bump |
|---|---|---|---|---|---|---|---|---|---|
| magic | Y | N | Y (C1) | Y | compiled constant | Y | must equal "ROCENVL1"; else REJECT | parser select | Y |
| format_version | Y | N | Y (C2) | Y | compiled supported set | Y | unknown => UnsupportedEnvelopeVersion, refuse before any crypto, keep file | selects parser | Y |
| key_version | Y | N | N (v5) | Y | compiled constant (3.1.1), never the header | Y | claim must equal the constant, checked BEFORE any key access; other => UnsupportedKeyVersion; never a selector | future rotation | Y when AAD binds it |
| algorithm_id | Y | N | Y (C3) | Y | compiled constant | Y | unknown => UnsupportedAlgorithm; no fallback | selects algorithm | Y |
| key_purpose | Y | N | Y (C4) | Y | compiled constant for the API called | Y | mismatch => REJECT | yes | Y |
| record_kind | Y | N | Y (C5) | Y | hardcoded intent of the calling API | Y | only 0x01/0x02 exist; mismatch => AEAD failure; any other value REJECT | yes | Y |
| visibility | NOT SERIALIZED | n/a | Y (C6) | N | notes: committed manifest entry, or caller intent after step-up, or the new value after a fresh-verified conversion; manifests: constant 0x00 | N (changes only by a new generation) | there is no header claim to compare; the AEAD with the expected C6 is the only check; recovery candidates try both values (4.2.5) | yes | Y |
| reserved | Y | N | Y (C7) | Y | compiled constant 0 | Y | non-zero => REJECT | future | Y |
| store_id | Y | N | Y (C8) | Y | 4.2 | Y | mismatch => REJECT as foreign store | local only | Y |
| note_id | Y | N | Y (C9) | Y | 4.2 | Y | mismatch => AEAD failure | yes | Y |
| generation | Y | N | Y (C10) | Y | 4.2 | N (increments) | mismatch => AHEAD/REVERT inconsistency | yes | Y |
| padded_len | Y | N | Y (C11) | Y | 4.2 | Y | must match file length and kind range; checked before read/alloc | yes | Y |
| nonce | Y | N | AEAD input | Y | transmitted | Y | length 12; reuse is a generation bug | yes | Y |
| ciphertext | Y | Y | AEAD | - | - | Y | padded inner structure checked after open | - | - |
| tag | Y | N | the mechanism | Y | transmitted | Y | failure => corrupt record, never empty | - | - |
Metadata that REMAINS readable by anyone with filesystem access under Option B: in every file: magic, format_version, key_version, algorithm_id, key_purpose, record_kind, reserved, store_id, generation, padded_len (a 1 KiB size bucket), note_id (notes) and the nonce; from the file system: file names (which also contain the note id and generation), the number of files, exact file sizes, creation/modification times and directory timestamps, and which files are notes versus manifests. Under Option B a reader can NOT tell which notes are private, and cannot read titles, bodies, per-note timestamps stored in the manifest, or ordering that reflects creation time (private entries carry `modified = null`).
Fields of the first-generation Envelope V2 sketch and where they went (frozen architecture v2 section 13 is the final word): `kdf_algo`, `kdf_params`, `salt` belong to WRAP envelopes, not data envelopes; a stored `aad` is REMOVED by design; `note_id_binding` is `note_id` in the AAD from a trusted source; `anti_replay_counter` is `generation` from trusted state, not an independent anchor (section 8).
### 3.4 Algorithm identification
`algorithm_id` selects among the app's own implementations only. Unknown id, unsupported version or invalid parameters fail closed
with a typed error, no decryption attempt, no fallback, file preserved. The id is in AAD, so relabelling a record fails AEAD once
more than one algorithm exists.
### 3.5 Nonce and tag policy (AES-256-GCM, `package:cryptography`, approved; no custom primitives)
Nonce 96 bits, random per seal from `Random.secure()`; tag 128 bits, never truncated. The nonce is generated inside the cipher, so callers cannot supply one. NIST SP 800-38D allows at most 2^32 encryptions under one key with random 96-bit nonces (collision probability about 2^-33 at exactly 2^32; about 2^-31 at 2^33).
THE LIMIT IS GLOBAL PER KEY. The NEK is derived identically from the MK on every device that holds the MK (restore, recovery), so invocations on all devices add up. A counter kept on one device cannot enforce that total: with a per-device cap of 2^31, two devices reach the limit, four reach twice the limit, eight four times. The per-device counter described in 3.6 is therefore NOT sufficient to enforce the global limit and must never be described as doing so. The policy that bounds the global total is N1 (3.6) with device-bound writer authorization (3.7).
RNG failure, or any exception while generating a nonce, aborts the seal; nothing is written. Chunked files (media) need a different construction and per-file keys, because chunk counts consume the budget quickly (section 10).
### 3.6 Cross-device nonce policy N1 and the diagnostic invocation counter (DR-37 approved with change; DR-40 C2b retired; DR-09 PENDING)
#### 3.6.1 Policy N1 (APPROVED WITH CHANGE)
1. Exactly ONE designated writing device per MK/NEK for the lifetime of that key. 2. Enforced through device-bound writer authorization (3.7), not a user-facing policy or warning. 3. Another device recovering the same MK may be allowed to read, but must be unable to write any vault record. 4. Writer authority is never transferred to another device while the same MK/NEK is retained, unless a separately reviewed transfer protocol is approved (none exists). 5. Lost-device and replacement-device recovery use a separately approved rekey and vault-migration procedure (DR-41; not designed). 6. GitHub multi-device synchronization remains blocked (Phase 6I).
Condition: if device-bound single-writer enforcement cannot be implemented and verified, N1 returns to PENDING and production encryption remains blocked. Until the enforcement exists and is verified on devices, Phase 6E and Phase 6I stay blocked.
Alternatives considered and not chosen: N2 device-scoped derived keys (needs an approved architecture change and a new derivation label); N3 deterministic device-specific nonces (rejected: a rolled-back counter or cloned device reuses a nonce, which is catastrophic for GCM); a policy-only single-writer statement (rejected by the owner).
#### 3.6.2 What the counter is, and is not
A plain, non-secret local record that counts the GCM encryption invocations this device intends and performs under the NEK. It is a DIAGNOSTIC TRIPWIRE only. It is NOT tamper-resistant, NOT a global counter across devices, NOT proof of the total number of invocations under a shared NEK, NOT proof against rollback, and NOT proof of compliance with the global GCM invocation budget. C1 and C2a remain subject to the unresolved durability, rollback and recovery issues of 3.6.4 and 7.6 and are not global, tamper-resistant invocation enforcement. It uses no key (outside the NEK scope, DR-27). Sealing it (variant C2b) was REJECTED and retired by the owner; no sealed-counter code, windowed self-reservation or record kind is part of the design. C1 (plain LTR) versus C2a (sealed LTR) remains PENDING DR-14.
#### 3.6.3 Counting and reservation rules (every NEW actual invocation)
A reservation must PRECEDE every new actual AES-GCM encryption invocation. "Invocation" means a call that asks the cipher to encrypt, whether or not it succeeds. Retry accounting:
| Event | New reservation required? |
|---|---|
| first encryption of a note file, a manifest, or (C2a) an anchor | YES |
| an AES-GCM call that fails or throws | it WAS an actual invocation: counted at its reservation, never refunded |
| an operation abandoned after its reservation and before any encryption | the reservation stays counted (overcount); not refunded |
| re-encryption after a failed attempt, or any new encryption of the same plaintext | YES: a retry that invokes AES-GCM again is a NEW invocation and needs a NEW reservation |
| recovery that creates new ciphertext: a reviewed restore (manifest commit), a first-observation anchor write or an anchor advance in C2a | YES |
| writing, copying, linking, renaming or retrying the storage commit of ciphertext that ALREADY exists | NO: no new invocation (the original one was already counted) |
| quarantine moves, TEMP-DUPLICATE handling, cleanup | NO |
Three cases are never confused: (a) a reservation made before encryption that was never used (an overcount, no ciphertext); (b) an actual invocation whose ciphertext failed to commit (counted, ciphertext may be an orphan); (c) already-generated ciphertext committed again (not a new invocation).
Reservation values per operation, FIRST ATTEMPT (k = encryptions expected; every re-encryption retry needs its own further reservation of the same kind):
| Operation | C1 (plain LTR) | C2a (sealed LTR, plain counter) | Artifacts encrypted |
|---|---|---|---|
| initial vault creation | 1 | 2 | M(1) (+ anchor in C2a) |
| create, save or convert a note | 2 | 3 | note file, manifest (+ anchor) |
| delete a note | 1 | 2 | manifest (+ anchor) |
| reviewed restore of an authenticated edit (the note file already exists) | 1 | 2 | manifest (+ anchor) |
| first-observation adoption (anchor write) | 0 | 1 | (anchor in C2a) |
| anchor advance after a post-commit crash | 0 | 1 | (anchor in C2a) |
Variant C0 encrypts the same artifacts as C1 without any anchor record. C0 has no counter and no anchor and is INELIGIBLE FOR PRODUCTION PERSISTENCE (7.6). C2b is retired and has no column. The quarantine journal and sync-state records are not approved and add no invocations.
#### 3.6.4 Reservation durability, failure classes and conditional crash behaviour
Overcount-only behaviour is CONDITIONAL: it holds only if the reservation was durably persisted before AES-GCM encryption began. A successful Hive write call does not by itself prove durable persistence, and Hive is not claimed to provide an atomic, durable reservation. Durability levels used in this document: D0 the write call returned (accepted by the library or OS buffers); D1 a flush was requested through the storage API; D2 file and directory synchronization completed through an approved primitive; D3 D2 plus demonstrated survival of process kill and power loss on the target device class. What is KNOWN: a Hive write returning gives at most D0. What is ASSUMED: nothing. What is UNVERIFIED: whether Hive reaches D1 or D2 on Android and whether any level reaches D3 on any device. No durability property of a reservation is established today.
| Failure class | Effect on the stored counter | Counting correctness | Status |
|---|---|---|---|
| process interruption | the last write may or may not have landed | overcount if the reservation landed before encryption; UNDERCOUNT if encryption happened and the reservation did not land | depends on durability; UNVERIFIED |
| application restart | the stored value is re-read | as above | UNVERIFIED |
| operating-system termination | same as process interruption | as above | UNVERIFIED |
| power loss | buffered writes may be lost or torn | possible undercount; torn record possible | UNVERIFIED; needs device evidence |
| filesystem failure | write error, truncation or corruption | unknown | detected only if the record fails validation |
| backup restoration | an older value returns | UNDERCOUNT, normally undetected | prevention (backups off) is itself unverified |
| local-state rollback by a writer | value lowered or deleted | undercount undetected, or COUNTER_UNKNOWN on deletion | not preventable |
| corrupt or missing record | record fails validation or is absent | unknown | COUNTER_UNKNOWN (3.6.5) |
Rule: where reservation durability cannot be established, the counter state is UNCERTAIN. Uncertain counter state never silently resets, rolls back or permits additional production encryption writes; the vault fails closed. Concretely: production encryption writes require that the reservation primitive has demonstrated durability at the level the owner requires (D3 evidence on the target device class, a DR-09/DR-30 decision) and that the confirmation in step 3 below succeeded; otherwise no encryption begins. This also blocks Phase 6E until evidenced.
Reservation protocol (proposal; DR-09 and DR-30 pending). 1 OBTAIN: read the persisted counter value C and validate it (record well-formed; C not below the lower bound implied by the newest verified manifest generation); an invalid or missing record is COUNTER_UNKNOWN. 2 RESERVE: compute C' = C + k with an overflow and hard-cap check. 3 PERSIST AND CONFIRM: write C' through the durable reservation primitive and confirm with the method the owner approves; reading the value back from the same library cache does not establish disk durability. 4 DURABILITY ESTABLISHED: exactly the demonstrated level, nothing more; today none. 5 ENCRYPTION MAY BEGIN only after step 3 is confirmed at the required level. 6 If reservation fails or its outcome is ambiguous: abort, begin no encryption, and mark the state uncertain when the outcome cannot be resolved. 7 A crash between reservation and encryption leaves an overcount of k if the reservation was durable, and, if it was not, the stored value may simply revert to C (harmless: no encryption had happened). 8 A crash after encryption and before commit leaves ciphertext that may be an orphan (4.2.5); the reservation remains counted; re-committing the SAME ciphertext needs no reservation, re-encrypting does. 9 If restored state is older than the state before encryption, the counter is below the true count: an undetected undercount unless the lower-bound check catches it; documented limitation.
Interaction note: the reservation primitive and the commit primitive (P-NOREPLACE) both depend on file and directory synchronization behaviour that is UNVERIFIED on Android; DR-09 and DR-30 must decide whether the counter lives in Hive (D0-D1 at best) or in a file written through an fsync-capable primitive (a separate approval).
#### 3.6.5 Missing, corrupt or uncertain counter state
Never reset silently to zero. The vault enters COUNTER_UNKNOWN when the record is missing, corrupt, below the manifest lower bound, unconfirmable, or when reservation durability has not been demonstrated: reads, listing and recovery continue; new encryption invocations (writes) are refused with a typed error until a visible recovery action (fresh verification and explicit confirmation) reseeds the counter. Reseeding options for the DR-09 review: (a) the lower bound derived from the newest verified manifest generation with an explicit "may undercount" acknowledgement; (b) a deliberately conservative floor chosen by the owner; (c) refuse writes permanently (rejected as too harsh). The value in (b) is a DR-09 decision and is not set here. Reseeding does not establish durability or global compliance.
#### 3.6.6 Persistence, crash, restoration and rollback behaviour (to be documented and verified before Phase 6E; reconciled with 3.6.4)
| Situation | Behaviour (conditional where stated) |
|---|---|
| persistence | a plain record; the storage mechanism is undecided (Hive or an fsync-capable file); Hive durability is UNVERIFIED and not assumed |
| crash | overcount only IF the reservation was durable before encryption (D3 evidence); otherwise undercount is possible and the counter is uncertain (3.6.4) |
| restoration (backup, app-data restore, snapshot) | the record reverts to an older, lower value: an undetected UNDERCOUNT; backups are disabled by the mandatory 6D rules but that prevention is unverified |
| rollback by a local writer | can lower or delete the record; deletion yields COUNTER_UNKNOWN; lowering is undetected |
| lock/unlock, restart, password change, vault recreation under the same MK | no change to the logical value; durability class as above |
| new MK (new first-device setup after a wipe, a future rekey) | the counter restarts for the new key (reset trigger, DR-31, PENDING) |
| another device with the same MK | its own counter, unknown to this device; no global total exists |
Threshold behaviour (DR-09, PENDING): the earlier 2^31 figure is a per-device alarm threshold only; whether to warn at 2^30 and refuse at 2^31, or only warn, is undecided; reaching it is a write lock until a rekey procedure exists. A commit-rate limit addresses runaway-write bugs and is proposed in 6C.
### 3.7 Device-bound writer authorization: the proposed enforcement of N1 (DR-38 PENDING; nothing here is approved, implemented or verified)
The owner requires that single-writer be ENFORCED by device-bound writer authorization. A shared symmetric NEK cannot cryptographically stop a holder of the MK from encrypting, so this section states exactly what is proposed, what it establishes and what it does not. Whether the mechanism achieves GLOBAL writer exclusivity under the offline recovery model is analysed in 3.8; the answer there is that a hardware-backed key alone does NOT establish it.
Proposed mechanism (needs approval as DR-38):
W1 DESIGNATION. The device that creates the MK through first-device setup is the designated writer for that MK; a device that obtains the MK by restore, recovery or GitHub restore is never a writer. This needs a trustworthy "created here versus restored here" fact from the authority layer; whether the existing authority record carries one is UNVERIFIED in source (a Stage 5 boundary dependency, S5-12). A missing or unreadable origin fact is treated as "restored" (fail closed).
W2 DEVICE-BOUND CREDENTIAL. At vault creation on the designated device a non-exportable asymmetric signing key is generated in the Android Keystore under the hardware assurance policy of 3.7.1. Its alias is bound to the MK's authority identity, not to a vault, so recreating a vault on the same device does not mint a second writer identity. Its public-key hash is the `writer_id`.
W3 WRITE GATE. Every operation that would perform a GCM invocation or finalize a vault file first requires a successful per-operation challenge (3.7.2). Failure: refused before the counter reservation and before any encryption, with a typed error. Read paths do not need the key.
W4 BINDING. `writer_id` is recorded in M(1)'s encrypted plaintext and is immutable across the manifest chain. Capacity: one more fixed field adds 79 bytes (computed for `,"writer_id":"<64 hex>"`); the worst-case 10,000-entry manifest stays at 2,040,832 padded bytes within the 2 MiB cap (headroom 56,320). The manifest schema stays OPEN for this field until DR-38 is decided.
W5 READERS. A restored device has no writer key, so its vault code is read-only. In the initial release it also has no vault files (backups disabled, synchronization blocked), so "may read" is a retained permission, not a working feature.
W6 NO TRANSFER. Writer authority never moves to another device with the same MK/NEK; replacement or lost-device recovery needs a rekey and vault migration (DR-41, not designed).
#### 3.7.1 Hardware assurance policy (proposal)
Production policy: the signing key must be demonstrably StrongBox- or TEE-backed; software-backed and UNKNOWN security levels fail closed unless the owner separately approves a weaker policy. The mechanism must not rely on an application-side boolean or an unverifiable claim that a key is hardware-backed. Required verification of the key's key-generation attestation (all UNVERIFIED on any device, to be established by device evidence):
| Check | Requirement |
|---|---|
| certificate chain | validate the full attestation chain; reject malformed, expired or non-chaining certificates |
| trusted roots | validate against an explicit, versioned set of trusted attestation roots shipped with the application; an unknown root fails closed |
| attested security level | the attestation extension's attestation and keymaster security levels must be StrongBox or TrustedEnvironment; Software or an unknown value fails closed |
| attestation challenge | the challenge supplied at key generation must be present and equal to the expected fresh value |
| key properties and purpose | algorithm and curve as specified, purpose = sign only, key generated on device, not exportable, user-authentication or invalidation properties as specified |
| application identity | the attested package name and signing-certificate digest equal Rocen's expected values, where supported and required by the trust model |
| boot state and device integrity | verified-boot and device-locked states are checked only if the owner decides to rely on them; unknown or unverified states then fail closed |
| revocation | check the attestation certificates against a revocation source; define the MAXIMUM PERMITTED AGE of cached revocation information; stale information fails closed (a revocation check needs network access, which conflicts with offline-only use: the trade-off is an open DR-38 question) |
| verification failure | if attestation cannot be verified for any reason, the key is not accepted, no writer is designated, and writes stay blocked |
Behaviour differs across devices: StrongBox availability, API-level support and attestation formats are NOT assumed identical on all supported devices; the supported API levels are unknown (DR-17), so this table cannot be completed. LIMITATION: key-generation attestation is meaningful chiefly to a REMOTE verifier. When the same application verifies its own key locally, a modified application can skip the check, so local verification gives assurance only against software-key substitution in unmodified flows. Attestation proves properties of one key; it does not prove that no other device registered a writer (3.8).
Key-generation attestation (once, at key creation) and the per-operation challenge (every write) solve different problems: the first establishes what kind of key it is, the second establishes that this operation was authorized now, for this exact state.
#### 3.7.2 Per-operation challenge protocol (proposal; replay protection reviewed in 3.7.2a)
Each write operation obtains a challenge and a signature before the counter reservation and before any encryption. The challenge contains: a cryptographically fresh, unpredictable value (at least 256 bits from the secure RNG); the `writer_id`; the local `store_id`; the intended operation (create, save, convert, delete, restore, anchor write); the expected manifest generation (or equivalent operation state) and the hash of the committed manifest it applies to; the PROCESS-INCARNATION IDENTIFIER (3.7.2a); the issue time on a monotonic clock; an expiry (a short validity, value to be set by DR-38); and a domain-separation string. The signature is computed with the writer key over a canonical, length-prefixed encoding of these fields.
Rules: SINGLE-USE WITHIN AN INCARNATION: a challenge is consumed on first use; the process keeps the set of consumed challenge values in memory and rejects a second use. ACROSS RESTARTS the in-memory registry is NOT relied on: a registry held only in memory is lost when the process ends, so it cannot by itself reject a captured, previously accepted challenge and signature after a restart (this was the gap in r4.2.2). Cross-restart replay rejection comes from the incarnation binding of 3.7.2a. REPLAY: a signature binds the writer, store, operation, expected manifest state and incarnation, so it cannot authorize another operation, another store, a later state or a later process. STATE BINDING: if the manifest generation or hash differs from the challenge when the operation reaches the reservation or the finalization, the operation aborts and a new challenge is required. STALE: a challenge older than its expiry, or issued by an earlier incarnation, is rejected before any use. SIGNATURE VERIFICATION: the signature is verified with the public key whose hash is the immutable `writer_id`; failure aborts. KEY INVALIDATION: an invalidated, removed or replaced key fails the signing step; writes stay blocked while reads and recovery work; recovery of write ability needs DR-41. FAILURE ORDER: a failure at any point happens before the reservation and before the first encryption, so it consumes no invocation budget and creates no ciphertext. A challenge never authorizes anything beyond the single operation it names.
#### 3.7.2a Replay protection across process termination and restart (documented for review; DR-38 stays PENDING)
Problem: an in-memory consumed-challenge registry does not establish replay rejection across process termination and restart. A challenge and signature that were accepted before the process ended can be presented again after restart, and, inside the expiry window, nothing in an in-memory registry would reject them.
Mechanisms evaluated:
| Mechanism | Rejects replay after restart? | Keeps operation, writer, store and manifest-state binding? | Dependence on persistence, durability or rollback | Limitations |
|---|---|---|---|---|
| In-memory consumed-challenge registry only (r4.2.2) | NO: lost at termination | yes | none | insufficient alone |
| PROCESS-INCARNATION BINDING plus the in-memory registry (proposed baseline) | YES for artifacts issued by an earlier incarnation: the incarnation identifier does not match | yes: the incarnation identifier is one more signed field | none: no persistent state; unaffected by rollback or loss of local storage | restoring process memory (a virtual-machine or emulator snapshot) restores both the identifier and the registry; a modified application can bypass the check |
| Persisted consumed-challenge log (Hive or a file) | yes if the write is durable and the log is not rolled back | yes | durability UNVERIFIED; a rollback or restore of local state reopens replay of consumed entries; growth and pruning needed | weaker than incarnation binding under local rollback |
| Persisted monotonic operation sequence signed into the challenge | yes if durable | yes | the same durability and rollback dependence; reuse of a sequence value after rollback | same as above |
| State binding only (manifest generation and hash) | partly: after a commit the state advances and an old signature fails; a failed or uncommitted operation leaves the state unchanged, so replaying the same operation against the same state stays possible | yes | none | insufficient alone |
| Expiry only (monotonic clock) | no: a restart inside the window reopens replay | yes | none | insufficient alone |
Proposal for review: a PROCESS-INCARNATION IDENTIFIER (a fresh random value of at least 256 bits drawn from the secure RNG at process start, held in memory only and never persisted) is included in every challenge and signature; verification rejects any challenge or signature whose incarnation identifier differs from the running process's. Combined with the in-memory single-use set (replay within an incarnation), a short expiry measured on the monotonic clock within the same incarnation, and manifest-state binding, a captured, previously accepted challenge/signature fails in every case: same incarnation (consumed), later incarnation (identifier mismatch), another operation/writer/store/state (signature binding), after expiry. A persisted log is not required and is not proposed as baseline because it depends on unverified durability and can be rolled back.
Preserved bindings: operation, writer identity, store identity, expected manifest generation and hash, incarnation, issue time and expiry, domain string.
LIMITATIONS, stated honestly: the verifier is the same local application, so the mechanism protects against stale artifacts, logs, crash dumps, bugs and replays by unmodified flows, not against a modified application; a process-memory snapshot restore restores the identifier and the registry together, and no persistent anchor repairs that, because persistent local state is restored as well; the mechanism does not make the writer gate a global exclusivity control (3.8).
Review outcome: documented and ready for owner review only. It is NOT approved. Planned tests ATT-19 to ATT-21 (plan r4.2.3) cover it; they are BLOCKED until DR-38 is decided.
#### 3.7.3 What the mechanism protects against, and what it cannot
Protects (for unmodified builds on non-compromised devices, if implemented and verified): a restored device that does not hold the writer key cannot pass the write gate; a clone of the writer device's SOFTWARE state cannot pass it either because the Keystore key does not travel; a captured signature cannot be replayed; an operation cannot be re-targeted at another state.
Cannot protect against: a modified application or a compromised or rooted device that already holds the MK and can derive the NEK and call the cipher directly, outside the gate; an independent installation that obtains the same MK by recovery and whose code does not enforce W1 (3.8); local state rollback that makes an old nonce reusable; deliberate nonce reuse by such a modified application. Hardware-backed writer authorization can protect the intended unmodified workflow but cannot, by itself, prevent an attacker holding the MK from invoking cryptographic operations outside that workflow.
Verification required before the mechanism can be approved or relied upon: (1) the replay-protection mechanism of 3.7.2a reviewed and approved; (2) hardware attestation verified on devices (ATT-01..ATT-09); (3) writer-origin verified: S5-12 must be CLOSED-VERIFIED with actual execution evidence (it cannot be marked verified from documentation) and the origin fact demonstrated (MDV-11); (4) the applicable device tests passed (ATT-10..ATT-21, MDV). DR-38 remains PENDING until all four are resolved.
### 3.8 N1 single-writer enforceability analysis (DR-37 conditional; DR-42 PENDING)
N1 was approved by the owner as the intended first-release direction, conditional on actual device-bound single-writer enforcement and verification. This section tests whether the proposed mechanism enforces exclusivity under the product's offline recovery model.
The scenario. Device A initializes Rocen, generates a hardware-backed writer key and derives the NEK from the MK. Device B recovers the same MK from the recovery phrase, receives neither A's vault files nor A's writer-binding record, generates its own StrongBox/TEE key and initializes a separate local vault. Both then hold the same MK and NEK, each a locally valid hardware-backed key and a locally valid registration, and each may believe it is the writer. A hardware-backed credential establishes properties of one key; it does not establish that another device has not independently registered. The recovery phrase is static and offline: it restores the MK and can carry or check no registration state.
The ten questions.
1. How does a new device learn whether the MK already has a writer? Offline it cannot: no trusted shared state exists. Only an external registry (GitHub: optional, untrusted and blocked), or the device's own knowledge of how it obtained the MK, can say anything. The only locally available fact is the ORIGIN of the MK on this device (created here or restored here), which W1 relies on.
2. How is the first writer's identity bound to the MK so another phrase holder cannot recreate it? It cannot be bound inside the MK or the phrase (both static). It is bound only to A's hardware key and A's local vault record; B cannot reproduce A's key, but B can create its own.
3. What happens if B recovers the MK but gets no vault or binding record? B looks like a fresh install with an existing authority. Under W1 an UNMODIFIED B treats itself as restored and refuses writes and vault creation, because the creation flow always generates a NEW random MK and the restore flow never marks a device as creator. This is exclusivity by the construction of the product's flows, not a cryptographic fact, and it depends on the origin fact (UNVERIFIED).
4. Can B create an independent vault using the same MK and NEK? Unmodified: no, if W1 holds. Modified app or rooted device: yes, nothing prevents it, and B can also encrypt records outside any vault.
5. What if A is lost? Nobody holds the writer key; no device may write. Recovery needs the separately approved rekey and migration (DR-41, not designed). With only a recovery phrase a new device obtains the MK but no vault data (there is no backup or sync) and, under N1, no write ability: a user who recovers cannot create notes until DR-41 exists. This is a major availability consequence and is stated, not hidden.
6. What independent information prevents two devices believing they are the writer? For unmodified builds: the disjoint origin facts (a MK is created exactly once, by one device; every other holder is restored) plus the non-exportable key that software-state cloning cannot carry. No independently trusted global registry exists; none is proposed as baseline.
7. Can the registration survive restoring the MK on a fresh installation? No: a fresh installation after recovery is restored, hence not a writer. A reinstall on the original device also becomes restored and loses write ability (availability cost, DR-41).
8. Can the registration record be rolled back, deleted or replaced? Yes: it is local state (the origin fact in the authority layer, the `writer_id` in M(1), the key in the Keystore). A local writer can roll back or delete the vault and manifest. A missing origin fact is treated as restored (fail closed); a deleted vault on the writer device can be recreated by the same device with the same key identity; a rollback of the manifest does not change the key. A compromised device can replace any of it.
9. What stops two independently initialized devices from each declaring themselves the first writer? Independently INITIALIZED devices have different MKs (each creation draws a fresh random MK, per the architecture documents; not re-verified here) and therefore different NEKs, so they do not share a nonce space; exclusivity matters only for devices sharing one MK, and those are restored, hence non-writers, in unmodified flows. A modified client can declare itself a writer; nothing local prevents it.
10. Recovery phrase only, no original device? The device obtains the MK and no vault data and cannot write under N1 (see 5).
Mechanisms compared (none adopted; none is recommended over the others without the owner's decision):
| Mechanism | Trust anchor | Availability needs | Rollback behaviour | Recovery behaviour | Limitations |
|---|---|---|---|---|---|
| M1 origin rule plus hardware key (W1+W2, proposed in DR-38) | the local flow that produced the MK, and the Keystore key | none (offline) | the origin fact and `writer_id` are local state and can be rolled back or deleted; missing origin = restored (fail closed) | none without DR-41 | no global registry; modified apps bypass; origin fact UNVERIFIED (S5-12) |
| M2 authenticated writer-registration record that must accompany recovery | whoever stores it (GitHub account or another service) | network and an account; contradicts offline-only recovery | repository history can be rewritten or rolled back | restore requires the record | untrusted remote; optional/blocked in this release; a phrase holder without the record is blocked |
| M3 owner-authorized registration or migration (rekey) | possession of the phrase and the password | the old data source for migration | none beyond the old key's retirement | creates a NEW MK/NEK and migrates data | any phrase holder can rekey; old and new vaults can coexist; needs DR-41 |
| M4 device-scoped derived keys (N2) | none needed: separate keys remove the shared nonce space | stable device identity | per-device budgets | per-device | architecture change: new derivation labels, device-identity privacy (S5-9), cross-device key discovery; NOT adopted; needs a separate owner decision (DR-42) |
Fundamental limitation, stated honestly: under a fully offline model in which any device can independently initialize or recover using only the same recoverable MK, with no pre-existing globally trusted registration state and no additional independent authority, GLOBAL single-writer exclusivity CANNOT be cryptographically enforced. It can be enforced only behaviourally, for unmodified builds, through the flow construction (W1) and the device-bound key, if their assumptions are verified; it cannot bind a modified client or a compromised holder of the MK.
Consequences recorded: N1 remains a PRODUCT RESTRICTION, not a demonstrated cryptographic security control. DR-37 remains conditionally approved only. Its enforcement condition is UNSATISFIED: nothing is implemented or verified. Production encryption and persistence under Phase 6E remain BLOCKED. N2 is not silently adopted, no existing key-derivation label is changed, and any device-scoped key architecture requires a separate owner decision (DR-42). This finding does not by itself prevent a separately authorized, isolated, test-only Phase 6B.

## 4. Trusted AAD and first-sync trust
### 4.1 Claims versus expectations (corrects the r3 header-derived AAD)
The original rule: never trust stored AAD or generation from the envelope as the security identity. Header bytes are CLAIMS used only to choose a parser (and are then required to equal the expectation); AAD is built from EXPECTED values from trusted state; a mismatch is refused before decryption and AEAD is the final check. Under Option B `visibility` has no header claim at all. A header that decrypts is not thereby trusted. The ONLY exception is the explicitly labelled first-observation mode (4.2.4), where no trusted expectation exists and the result is marked accordingly.
### 4.2 Expected-value mapping, defined separately for note and manifest records
"Anchor" below means the trusted local anchor if one is approved (DR-14: plain LTR, or sealed LTR). Until DR-14 is decided no anchor is assumed; without an anchor every open of an existing vault is a first observation for store_id and manifest generation (4.2.4). Everything else in the mapping is anchor-independent.
#### 4.2.1 Note records (record_kind 0x01)
| Comp | Read an existing note | Create a new note | Update | Convert (either direction) | Authenticated recovery candidate (4.2.5) |
|---|---|---|---|---|---|
| C0 context, C1 magic, C2 format_version, C3 algorithm_id, C4 key_purpose, C7 reserved | compiled constants | same | same | same | same |
| C5 record_kind | 0x01 (API intent) | 0x01 | 0x01 | 0x01 | 0x01 |
| C6 visibility | manifest entry `vis` | caller intent: normal, or private only after step-up and grant for the reserved id | manifest entry `vis` (unchanged) | opening the old record uses the old `vis`; the new record uses the new value chosen after a FRESH verification | both values are tried: entry.vis and its opposite |
| C8 store_id | `store_id` of the committed manifest (itself AEAD-verified) | same | same | same | same |
| C9 note_id | manifest entry id selected by the UI | the id reserved in this session (random, not in manifest or tombstones) | entry id | entry id | entry id |
| C10 generation | entry.gen | 1 | entry.gen + 1 | entry.gen + 1 | entry.gen + 1 |
| C11 padded_len | entry.padded_len | computed from the content (1 KiB bucket) | computed | computed | file length minus 86 |
Header claims compared with these expectations before AEAD: magic, format_version, key_version (constant), algorithm_id, key_purpose, record_kind, reserved, store_id, note_id, generation, padded_len. There is no visibility claim.
#### 4.2.2 Manifest records (record_kind 0x02)
| Comp | Normal open (anchor present) | Writing the next manifest | Initial vault creation | First-observation adoption (no trusted anchor) | Recovery: adopt a previous manifest |
|---|---|---|---|---|---|
| C0, C1, C2, C3, C4, C7 | compiled constants | same | same | same | same |
| C5 record_kind | 0x02 (API intent) | 0x02 | 0x02 | 0x02 | 0x02 |
| C6 visibility | 0x00 constant (a manifest has no visibility; it is not read from any state) | 0x00 | 0x00 | 0x00 | 0x00 |
| C8 store_id | the anchor's store_id | the committed manifest's store_id | a freshly generated random 128-bit value (trusted because this process just created it) | UNTRUSTED CLAIM from the candidate file header, labelled first observation | the anchor's store_id (or, with no anchor, the first-observation claim, labelled) |
| C9 note_id | 16 zero bytes (constant for manifests) | same | same | same | same |
| C10 generation | the anchor's manifest generation m, or m+1 for a post-commit crash; the file name and the header are never the source | previous committed generation + 1 | 1 | UNTRUSTED CLAIM: the highest generation number found, labelled first observation, accepted only if the AEAD verifies and the inner `manifest_gen` equals it | the generation of the manifest being adopted, taken from the anchor; with no anchor a first-observation claim |
| C11 padded_len | file length minus 86 (checked against the header claim and the 2 MiB bound before reading) | computed from the content | computed | file length minus 86 | file length minus 86 |
Without an approved anchor (DR-14 option c) the "normal open" column does not exist: every open of an existing vault is the first-observation column, labelled "no rollback verification". The manifest's authenticity then rests on the NEK (AEAD), its internal consistency and its hash chain, not on any local freshness state.
#### 4.2.3 Initial vault creation
Preconditions: an established authority, a live session token, the writer gate (3.7) passed, and a vault root that is absent or contains no vault files. Any other state is not creation (it goes to 4.2.4 / recovery).
1 Create `rocen_vault/notes/{m,n,q}`. 2 Generate `store_id` (16 bytes, secure RNG). 3 Reserve the counter (k = 1 in C1, 2 in C2a; none in C0). 4 Build manifest content M(1): `v=1`, that `store_id`, `manifest_gen=1`, `prev_manifest_sha256` = 64 zeros, empty `entries` and `tombstones` (and `writer_id` if DR-38 is approved). 5 Seal with the 4.2.2 "initial creation" values (C8 = the new store_id, C10 = 1, C6 = 0x00, C9 = zeros, C11 = 1024). 6 Write a temp file in `m/`, flush, finalize with the no-replace primitive (6.1a) to `m/manifest.00000000000000000001.rnv`, read back and verify. 7 If an anchor is approved, create it only after the read-back. 8 Report the vault ready.
Crash outcomes: before the finalization the directory has no manifest and no note files: NEW_VAULT_INCOMPLETE, creation restarts with a new store_id (nothing existed to protect). AFTER the finalization and before the anchor exists: a verifying M(1) with no anchor. This is NOT completed automatically (r4.2 allowed it; the owner withdrew that exception). It is treated as an existing vault with no trusted anchor and goes through the explicit first-observation procedure (4.2.4). Known-answer vector for the initial manifest AAD: KAT-5 in the test plan.
Why no automatic completion: the design has no reliable evidence that distinguishes a genuinely interrupted initial creation from a partial rollback that left an old empty manifest. Enumerating the possible histories (genuine creation interrupted before the anchor write; a rollback of the vault directory to creation time with the anchor lost; an attacker clearing the anchor of an empty vault) shows they leave the IDENTICAL observable state, an empty verifying M(1) with no anchor. Unreferenced note files next to an empty M(1) prove the vault is NOT a fresh creation (a note cannot exist before the creation procedure has finished), but the absence of such files proves nothing, because a rollback can remove them too. A persistent "creation in progress" marker would be a new record that is itself only as reliable as the plain Hive store, so it is not treated as reliable evidence either. Therefore, unless reliable evidence of genuine first creation exists, the explicit first-observation procedure is required: nothing silently establishes a trusted anchor.
#### 4.2.4 First-observation adoption (a vault exists and no trusted anchor)
Applies when an existing vault is found and no anchor exists or it is absent/corrupt (always, if DR-14 option c), and it applies EQUALLY to an empty verifying M(1) with no anchor.
1 Require an unlocked session, a fresh password verification and an explicit user confirmation, showing what was found: the manifest generation, the number of entries and tombstones, and the NUMBER OF UNREFERENCED NOTE FILES (a non-zero number is evidence against a fresh creation). 2 Enumerate manifest files by the fixed name pattern; pick the highest generation number N (a claim). 3 Parse the header; require record_kind 0x02 and the compiled constants; read store_id S as a claim; require N equal to the header generation. 4 Build the AAD from the explicitly untrusted claims S and N, with padded_len = file length minus 86, and open with AES-GCM. A failure ends here: RECOVERY_REQUIRED, nothing changed, no silent fallback to an older manifest. 5 Parse the manifest strictly; require the inner `store_id` = S and `manifest_gen` = N; verify the hash chain against every retained previous manifest file that is present; a break is RECOVERY_REQUIRED. 6 Classify the files against the manifest as in 7.4 (note files use C8 = the manifest's store_id); unreferenced note files stay in quarantine, unopened, with no automatic restore. 7 Adopt: record S and N as the anchor (if an anchor is approved; in C2a this is one sealed write whose invocation is reserved first) or as session-local expectations (if not), and mark the vault "FIRST OBSERVATION: no rollback verification". Nothing else is written.
Bypass guard: first-observation adoption is an explicit, session-bound, fresh-verified and confirmed recovery action. It is NEVER invoked from list, open, read, write or conversion paths, no read or list API accepts an "adopt" option, adoption does not decrypt or display note content, and normal read paths cannot reach it (a test asserts this, T-BYPASS).
What it establishes: the manifest was produced by a holder of the NEK and is internally consistent. What it does not: that it is the latest, that it was not replaced by an older consistent copy, or that it belongs to this device's history.
#### 4.2.5 Authenticating an unreferenced note file after a crash (recovery)
Rule: no header value is used as an ordinary trusted expectation. The only recovery expectations are derived from the committed manifest. For each committed entry E (id, gen g) a file named for (E.id, g+1) is the only authenticable "ahead" file: the expectation is note_id = E.id, generation = g+1, store_id = the committed manifest's, padded_len = file length minus 86, visibility in {E.vis, the opposite} (at most two AEAD attempts; the file name only selects which manifest-derived candidate to test). Success means "authenticated, unsaved edit": it stays in quarantine, may be offered for a reviewed restore that re-commits it through the normal manifest commit after a fresh verification, and is never adopted automatically. Failure means quarantine as unauthenticated.
Everything else has NO safe recovery expectation and is retained in quarantine unopened, with no automatic restore: temporary files (random names, no id/generation); a new-note file whose id is not in the manifest or tombstones (the reservation lived only in memory); a file with any other generation; a file whose id is in the tombstones with generation <= last_gen (a resurrected deletion); names that do not match the patterns. Whether a user-reviewed "first-observation restore" of a new-note orphan should ever be offered is a separate decision (DR-36, PENDING; default: not offered, the file is only retained). Orphan recovery is likewise never a read path: it runs only from the recovery screens after fresh verification and confirmation, never from list, open or read, and a reviewed restore re-commits through the normal manifest commit (a new reservation, the writer gate and the same authorization rules).
### 4.3 Canonical encoding and the exact AAD contract (DR-03 approved with change: twelve components, 128 bytes; visibility from trusted state; Option B)
A COMPONENT is one length-prefixed item. The AAD has TWELVE components: C0 is the context and C1..C11 are ELEVEN DATA FIELDS. Under Option B the header has ELEVEN fields; the AAD data fields are the header fields except `key_version`, plus `visibility`, which is in the AAD but not in the header.
Encoding: `LP(x) = u32be(len(x)) || x`; `AAD = LP(C0) || ... || LP(C11)`; strings are UTF-8 with no normalization (the only string, C0, is ASCII); u64/u32 are big-endian; single-byte fields are one byte; no component may be empty or mis-sized (the encoder throws); generation 0 is invalid. The component order is UNCHANGED from r4.1.
| Comp | Name | Type | Data bytes | Prefix | Source (4.2) | Header offset |
|---|---|---|---|---|---|---|
| C0 | context `rocen:note-envelope:v1` | UTF-8 | 22 | 4 | constant | (not in header) |
| C1 | magic `ROCENVL1` | bytes | 8 | 4 | constant | 0 |
| C2 | format_version | u8 | 1 | 4 | constant | 8 |
| C3 | algorithm_id | u8 | 1 | 4 | constant | 10 |
| C4 | key_purpose | u8 | 1 | 4 | constant | 11 |
| C5 | record_kind | u8 | 1 | 4 | API intent | 12 |
| C6 | visibility | u8 | 1 | 4 | trusted state only (4.2) | NOT SERIALIZED |
| C7 | reserved | u8 | 1 | 4 | constant (0) | 13 |
| C8 | store_id | bytes | 16 | 4 | 4.2 | 14 |
| C9 | note_id | bytes | 16 | 4 | 4.2 | 30 |
| C10 | generation | u64be | 8 | 4 | 4.2 | 46 |
| C11 | padded_len | u32be | 4 | 4 | 4.2 | 54 |
(`key_version`, header offset 9: not a component. The header ends at offset 58.)
Independent length check, two ways: data 22+8+6x1+16+16+8+4 = 80, plus 12 x 4 = 48, total 128; or (4+22) + 11 x 4 (44) + 58 data bytes = 128 (58 = the 57 header bytes other than key_version, plus the 1 visibility byte).
CORRECTED header/AAD correspondence (the r4.1 assertion "C1..C11 concatenated equal the header minus key_version" is INVALID under Option B and is withdrawn): the concatenation of C1..C11 with C6 REMOVED equals the 58-byte header with the `key_version` byte removed (57 bytes); C6 is compared separately against the expected visibility supplied from trusted state.
Contract rule: implementation and tests use ONE shared constant table (names, types, lengths, order, header offsets); a test decodes every produced AAD into components and compares with this table.
Verification performed in this documentation phase (a script over hex strings, NOT the Dart code): five vectors (KAT-1..KAT-5) were rebuilt and decoded: exactly 12 components, lengths [22,8,1,1,1,1,1,1,16,16,8,4], 128 bytes, C0 = the context, the corrected correspondence holds, changing `key_version` in the header leaves the AAD unchanged, and the AAD sha256 values of KAT-1, KAT-2 and KAT-3 are IDENTICAL to r4.1 (the AAD bytes did not change; only the header vectors did). Header vectors are 58 bytes (STAGE6-TEST-AND-ACCEPTANCE-PLAN-r4.2 section 1.1).
Status: the context string and length-prefix primitive are APPROVED (owner message); DR-03 is APPROVED WITH CHANGE as described; the vector set remains subject to the Phase 6B review. If the field set or order changes, vectors are recomputed by script.

### 4.4 `store_id` (APPROVED, owner message: one random 128-bit, non-secret, authenticated through AAD)
Created once per local vault by the vault, from the secure RNG, never derived. Its trust root is the Local Trust Record (4.5).
Specific need for a SECOND identifier (account-level) arises only for GitHub sync (section 9) and only under one of its two
options; none is introduced now (DR-04).
### 4.5 Trust anchor and the Local Trust Record (LTR) (PENDING DR-14; not part of the approved design)
No anchor record kind exists (DR-19: only 0x01 and 0x02). The LTR is a candidate local, non-secret record `{v, store_id, manifest_gen, manifest_file_sha256}` in `rocen_settings_box`. It is NOT an independent freshness anchor: a root attacker, a whole-app-data snapshot restore, or anything that resets both the vault and the Hive box defeats it. It is written after the manifest read-back (variants that have it, 7.6). Three variants are carried for Phase 6C review: C0 no anchor; C1 plain Hive LTR; C2 sealed LTR (needs a new record kind and an explicit NEK-scope revision, therefore its own approvals).
For variants C1/C2 (when an anchor exists):
| Situation | LTR | Manifest | State and action |
|---|---|---|---|
| fresh install, no vault directory | absent | absent | NEW VAULT (4.2.3) |
| normal | present | present, gen = LTR gen or LTR gen + 1 with matching chain | OPEN; advance the LTR if +1 and the chain verifies |
| manifest older than LTR | present | gen < LTR gen | ROLLBACK SUSPECTED: recovery required, not empty |
| LTR absent, vault present (including an empty verifying M(1)) | absent | present | FIRST OBSERVATION (4.2.4), never silent, never auto-completed |
| manifest missing or unreadable, files present | any | missing/corrupt | RECOVERY REQUIRED; never an empty vault |
| LTR present, vault directory empty | present | absent | VAULT MISSING: recovery required |
| LTR corrupt | corrupt | any | treated as absent with an explicit notice |
For variant C0: every open of an existing vault is first observation (4.2.4); ROLLBACK SUSPECTED, VAULT MISSING and the LTR states do not exist; a missing or unreadable manifest is RECOVERY REQUIRED; no rollback verification is claimed in any state.
Cryptographic integrity (AEAD), identity binding (AAD note_id/store_id/kind/visibility), freshness, anti-replay, rollback detection and first-sync trust are different properties; AES-GCM alone gives only the first, and with trusted-expectation AAD the second. None of the others is claimed beyond section 8.
First-sync cases for notes arriving from elsewhere are in section 9.
### 4.6 Readable metadata (DR-12: Option B approved with change)
Decision: remove `visibility` from the serialized header; keep it in the AAD (C6) sourced only from trusted expectations (4.2). The metadata that remains visible is listed in 3.3. The alternatives that were compared are kept for the record (A as r4: header carried visibility; C: random file names and no note id/generation in the header or name; D: coarser size buckets): C was not chosen (it would leave unreferenced files unattributable after a lost manifest) and D was not chosen (the 1 KiB bucket is owner-approved). Consequences of Option B recorded: the header is 58 bytes; the file length is 86 + padded_len; the parser has no visibility claim to check; the AAD bytes and AAD vectors are unchanged; header vectors changed; recovery of an ahead file tries visibility in {entry.vis, opposite} (4.2.5); manifest entries still carry `vis` and are the only stored source of visibility; the note list is unchanged; corruption of the manifest means private/normal status of files cannot be learned without it (an explicit consequence: unreferenced files stay in quarantine, 4.2.5).
Residual exposure that no option removes in a file-per-note vault: note ids and generations in names, file count, exact sizes, and timestamps. Activity patterns are visible. These are limitations, not guarantees (threat model r4.2 section 0).

## 5. Key architecture
### 5.1 Hierarchy (existing, IMPLEMENTED per source read; nothing changes)
```
 password (typed) ---Argon2id--> Password-KEK --wraps--+
 mnemonic (never stored) + password --Argon2id--> Recovery-KEK --wraps--+--> MK (256-bit CSPRNG, independent, one per data set)
 Keystore/StrongBox key (hardware wrap, device-local)  --wraps--+          |
 password verifier = Argon2id(password,saltVerifier): authentication ONLY (never key material)
                                                       HKDF-SHA256(MK, info=label, salt=empty/32 zero bytes)
                                  +---------------------------+---------------------------+
                                  v                           v                           v
                    NEK  "rocen:v2:notes"        TEK  "rocen:v2:github_token"     (future domain keys: not approved)
```
### 5.2 Ownership table
| Key | Purpose | Generation / derivation | Owner and storage | Lifetime | Authorized callers | Exportable | Revocation | Lock cleanup | Exposure consequence | Multi-device |
|---|---|---|---|---|---|---|---|---|---|---|
| MK | root | CSPRNG once | `SessionKeyMaterial` only while UNLOCKED; wrapped copies at rest | session | session library | no | rotation (not built) | buffers overwritten best effort, references dropped (13.1) | everything | same MK across devices via restore |
| Password-KEK / Recovery-KEK | wrap MK | Argon2id | transient | during wrap/unwrap | master-key service | no | password change re-wraps | buffers overwritten best effort, references dropped (13.1) | MK access | per-device KDF tier is in wrapper params |
| Password verifier | authentication only | Argon2id | local record | persistent | step-up/unlock | no | password change | n/a | offline guessing only | n/a |
| NEK | private AND normal notes | HKDF(MK,"rocen:v2:notes") | `SessionKeyMaterial`; leased copy in cipher | session | `SessionNoteCipher` via the vault only | no | rotation (not built) | buffers overwritten best effort, references dropped (13.1) | all notes | derived identically everywhere |
| TEK | GitHub token ONLY | HKDF(MK,"rocen:v2:github_token") | `SessionKeyMaterial` | session | token path only | no | rotation | buffers overwritten best effort, references dropped (13.1) | token | derived identically |
Rules preserved: MK from a CSPRNG; verifier never key material; `SessionKeyMaterial` the live owner; `MasterKeyManager` not a second
permanent owner; raw bytes do not leave the boundary (the cipher takes a leased copy and disposes it); lock invalidates sessions.
Memory limitation (documented in source as D14): the `cryptography` package may hold copies of key bytes that Dart code cannot overwrite; see 13.1 for the exact lifecycle guarantees.
Scope rules (APPROVED, owner): NEK is used exclusively for the notes domain and TEK exclusively for GitHub token encryption. DR-27 (approved with change): NEK covers note records (kind 0x01) and the note-vault manifest (kind 0x02), which is note-vault metadata. It does NOT cover the LTR or the seal counter: they are plain, non-secret records that use no key, and if DR-14 later approves a sealed form or a quarantine journal / sync-state record, that requires DR-14 (and DR-11/DR-19) approval and an explicit architecture revision before NEK is used for it. No other domain, cache, index or counter uses NEK or TEK, and TEK is used for nothing except the GitHub token path, in any phase.
### 5.3 Keys for TODO, clipboard, media, YEAR events, ideas (NOT approved; persistence stays disabled)
The frozen architecture anticipates future domain keys "derived identically" (diagram note, v3 section 9). Options compared:
| Option | Security | Cost / changes | Nonce budget | Multi-device | Rotation |
|---|---|---|---|---|---|
| A. One HKDF domain key per domain (e.g. `rocen:v2:todo`, `...:events`, `...:ideas`, `...:clipboard`) | best separation; a leaked domain key exposes one domain | new labels (protocol contract change, owner approval); `SessionKeyMaterial` gains fields; key-ownership audit tests updated; nothing stored | separate per domain | automatic, all devices derive the same | per-domain rotation possible later |
| A'. One shared "application data" key, domain only in AAD | weaker (one key for all) | one label | shared, consumed faster | automatic | all-or-nothing |
| B. Per-record random DEK wrapped by a domain key | nonce budget per record is trivial; per-record rotation | every record carries a wrapped DEK; extra AAD and failure modes; larger code | negligible | DEK travels inside the record, so interoperable | per-record |
| C. Per-file random key (large media) wrapped by a domain key, chunked AEAD | required for big files | library decision (no vetted streaming AEAD in the current dependency set), temp-file design | per file | travels in the file header | per file |
Recommendation (PROPOSAL, needs owner approval, DR-05): A for small structured records (TODO, events, ideas, clipboard metadata) and C for
media (later). A' is rejected. B only if per-record rotation becomes a requirement. NEK must not be reused beyond notes; TEK must
not be reused at all. Until approved, each domain gate stays disabled.

### 5.4 Separate key designs and separate persistence gates per domain (DR-28 approved with change: names and semantics ONLY)
Each domain gets its OWN key design (5.3, phase 6F) and its OWN gate. The owner approved the master switch and these independent per-domain gate NAMES AND SEMANTICS only. All gates remain false; no gate implementation or activation is authorized. Names (design only; no code is changed), all default false:
| Gate (proposed) | Domain | Key | Flips only when |
|---|---|---|---|
| `noteVaultPersistenceAvailable` | private and normal notes | NEK (existing) | G-6E (all note tests, Stage 5 prerequisites per 14, device evidence, independent review, owner approval) |
| `todoPersistenceAvailable` | TODO | per-domain key design approved in 6F | its own acceptance in 6G |
| `clipboardRecordPersistenceAvailable` | clipboard records/metadata | its own | its own acceptance in 6G |
| `clipboardMediaPersistenceAvailable` | clipboard media/thumbnails | per-file design | 6H |
| `yearEventPersistenceAvailable` | YEAR events | its own | its own acceptance in 6G |
| `ideaPersistenceAvailable` | ideas | its own | its own acceptance in 6G |
Approval of domain-key separation (as a principle) and of the persistence-gate names and semantics (DR-28) does NOT authorize their implementation or activation; the key plan for TODO, CLIP, YEAR and ideas (DR-05) remains PENDING, and every gate stays false. The existing `protectedApplicationPersistenceAvailable` stays as a master switch: a domain is effective only if the master AND its own gate are true, and the master is not flipped until at least one domain has passed its
acceptance. Flipping one gate must never enable another; a test asserts independence (and that production code cannot set a gate at runtime). Until a domain's key design is approved its gate stays false and no code path
may store that domain's data through the note vault, NEK or TEK.

## 6. Local private-note vault (owner D13: app-private files, one encrypted file per note, encrypted manifest, no Hive for note content)
### 6.1 Layout
```
<getApplicationSupportDirectory()>/rocen_vault/notes/
  m/manifest.<gen:20 digits>.rnv     encrypted manifests; newest verified = committed; retain per DR-08
  m/<random 32 hex>.tmp              in-flight manifest write (same directory as its final name)
  n/<note_id:32 hex>.<gen:20>.rnv    one file per note per generation
  n/<random 32 hex>.tmp              in-flight note write (same directory as its final name)
  q/<random 32 hex>.q                quarantine (opaque names; never auto-deleted)
```
Temporary files live in the SAME directory as the file they will become (DR-39 condition: same filesystem, preferably the same directory); they are recognised only by the pattern `^[0-9a-f]{32}\.tmp$`. The earlier separate `t/` directory is removed.
Outside the vault: an anchor record only if DR-14 approves one (4.5); quarantine metadata (a journal) does not exist unless DR-11 and DR-19 are approved, so quarantined files are only opaquely named and identified by their authenticated headers. No file name derives from titles, content, passwords or keys.
Prevention: names are built only from the fixed patterns and are never concatenated with external strings (path traversal); directory listing results not matching a pattern are quarantined, not opened; symlinks and non-regular files are rejected using `FileSystemEntity.typeSync(path, followLinks: false)` and the resolved path must stay under the vault root; random 128-bit ids make duplicates and collisions negligible; an existing final name is a COLLISION handled by 6.1a (never overwritten).
Cross-vault substitution: store_id in the AAD and the anchor; files from another vault fail the header check and AEAD.
Directory API: `path_provider` is not a direct dependency; `pubspec.lock` is NOT in the supplied package, so the resolved version cannot be read here (UNRESOLVED INPUT, DR-17). To my knowledge `hive_flutter` depends on `path_provider` already. `getApplicationSupportDirectory()` on Android maps to the app's internal files directory (verify at runtime on a device). An app-private path does not make content encrypted and does not stop backups: encryption is the envelope; backups are handled in 6D by the mandatory Android rules.
### 6.1a Atomic no-replace finalization primitive P-NOREPLACE (DR-39 APPROVED WITH CHANGE for implementation planning; nothing is implemented or verified)
Why it is needed: `File.rename` replaces an existing destination on POSIX, and an existence check followed by a rename is NOT atomic no-clobber (a competing writer can create the name in between). No atomic no-overwrite guarantee is claimed from `File.rename` plus a pre-check anywhere in this design, and `File.rename` is never used to finalize a vault file.
Primitive (Android; the project already uses `dart:ffi` and `package:ffi` in `lib/core/ram_lock.dart`, so no new dependency; the FFI binding to libc `link`, `unlink` and `fsync` is the proposal):
1 Preconditions: temp and final names are in the same directory (hence the same filesystem) and match the fixed patterns; the destination name does not follow a symlink.
2 Make the temp file's content durable as far as the platform allows (flush/fsync of the file).
3 `link(temp, final)`: if the destination exists the call fails with EEXIST: that is a COLLISION: abort, replace nothing, enter RECOVERY_REQUIRED, leave the temp file for quarantine. Any other error aborts. An unsupported errno (for example EPERM/ENOSYS/EXDEV) means the primitive is unavailable: FAIL CLOSED (no fallback to `File.rename`, no other replace path).
4 Synchronize the directory (an FFI `open`/`fsync` on the directory descriptor) so the new name is as durable as the platform allows.
5 `unlink(temp)`, then synchronize the directory again.
6 Read the file back through its final name.
Crash after step 3 and before step 5: two names reference the same complete content (the final name and the temp name). The final name is already published atomically (this is the commit for a manifest). On recovery a temp-pattern file whose bytes equal a referenced final file is a TEMP-DUPLICATE: it loses no data when its name is removed; its handling (quarantine by default, or the unlink that finishes the primitive) is part of DR-20 (PENDING) and until then it is moved to quarantine, not deleted.
Capability probe (fails closed): at vault creation and at each vault start, in the actual vault directory on the actual device, create a probe file A with a random name, `link(A,B)` must succeed; a second `link(A,B)` must fail with EEXIST; `link(A,C)` where C is a different existing probe file must fail with EEXIST and C's content must be unchanged; the probe files are unlinked. Any other outcome, or any exception, means "persistence unavailable": the vault refuses to enable and nothing is written. The probe result is kept in memory only.
Documented requirements, not claims: file and directory synchronization behaviour on the supported filesystems (ext4/f2fs) and Android versions must be demonstrated on devices; hard-link support in the app-private directory on every supported API level is UNVERIFIED; SELinux/OEM variance is UNVERIFIED. This approval covers the primitive for implementation planning only, not its implementation or any durability claim.
Alternatives not chosen: a single-writer assumption with a pre-check (DR-39 alternative B, not chosen; no atomic claim); native Kotlin `Files.createLink` through a platform channel (DR-39 alternative C, not chosen; more native surface).
### 6.2 Encrypted manifest (record_kind 0x02)
Strict JSON, compact, closed keys, no duplicate keys, UTF-8, inside the padded inner structure `u32be(content_len) || content || zeros`:
```
{"v":1,"store_id":"<32 hex>","manifest_gen":<u64>,"prev_manifest_sha256":"<64 hex>",
 "entries":[{"id":"<32 hex>","gen":<u64>,"vis":0|1,"padded_len":<int>,"file_sha256":"<64 hex>","modified":<int|null>}],
 "tombstones":[{"id":"<32 hex>","last_gen":<u64>}]}
```
`modified` is null for every private entry and an integer for normal entries. `file_sha256` covers the complete stored note file.
Rules M1-M6 (sorted unique ids, per-note gen strictly increasing and equal to the file header gen, tombstone `last_gen` bars
resurrection, manifest_gen +1 with hash chain, MISSING/ORPHAN/INCONSISTENT handled only by recovery, no titles/previews).
Authority: the newest manifest that verifies (AEAD under AAD built from LTR expectations, chain intact) is the committed record set.
An unreadable or missing manifest is never an empty vault (4.5 table, section 7).
### 6.3 Capacity (computed with a deterministic worst-case serializer; the test in the acceptance plan re-proves it)
Entry 203 bytes worst case (194 private), tombstone 73, fixed 208. 10,000 entries: 2,040,207 bytes JSON, 2,040,832 padded, headroom
56,320 under 2,097,152. TRAP: adding a sync-trust field `"t":0..2` (+6 bytes/entry) gives 2,100,207 JSON / 2,100,224 padded, which EXCEEDS the cap by 3,072 bytes;
adding a 20-digit seal counter is worse. Hence manifest v1 carries neither; per-note sync state lives in a separate encrypted record
designed in 6I, and the seal counter lives in its own record (3.6). Any new manifest field requires recomputing this table and bumping `v`.
At the 10,000 combined limit, creating or importing a note is refused with a typed "vault full" error; edits, conversions and
deletes continue (a delete turns an entry into a tombstone, count unchanged). Tombstones are never silently discarded. If the vault
fills with tombstones only a separate, owner-approved, fresh-verified, user-confirmed compaction could reclaim slots (DR-07), and it
would reduce resurrection detection. Warning at 9,000. A rewrite of a ~2 MB manifest happens on every commit at full capacity: measure.
### 6.4 Titles and metadata confidentiality
Original architecture, final: titles of protected notes are encrypted with the body (v2 reversed the v1 recommendation; v3 confirmed).
Interim and r2/r4 proposals: encrypted. Owner: confirmed "encrypt titles unless a documented feature requires otherwise" and "every note
is encrypted". Comparison: (a) encrypted title: no title leakage via filesystem, backup or index; list needs either a placeholder or a
decrypt; no search index over titles (a plaintext index would leak and is forbidden); authenticated automatically. (b) visible but
authenticated title: cheap list, search possible, leaks category and specificity to anyone with file access, and must still be AAD-bound.
Recommendation: (a) for all notes. Private rows show "PRIVATE NOTE" only, with no title, preview, timestamp or creation-correlated order
(grouped, ordered by random id; `modified` null; gen/size never displayed). Normal-note rows: titles come from decrypting only the
visible window of note files after unlock (bounded work, no title cache in the manifest because of 6.3); a title cache would need a smaller
entry cap (DR-06). Search: decrypted-title/body search only in memory for the unlocked session; no persistent index. Accessibility
labels and notification text use the same opaque strings. Backup visibility: none, because backups are disabled (6D).

## 7. Crash consistency and recovery
### 7.1 What the platform does and does not guarantee
| Claim | Status |
|---|---|
| `File.writeAsBytes(flush: true)` / `RandomAccessFile.flush()` request the OS to push file data to storage | documented API intent; power-loss durability is PLATFORM-DEPENDENT, not proven |
| `File.rename` within one filesystem replaces an existing destination (POSIX rename) | NOT used for finalization: it is not a no-replace primitive. Vault finalization uses P-NOREPLACE (6.1a); the durability of directory entries is documented, not claimed |
| `link()` across filesystems | fails (EXDEV); the vault keeps temp and final in the same directory, so this cannot occur in normal operation and is a fail-closed condition |
| other platforms | the vault is Android-only; other platforms stay disabled |
| a process kill during write | leaves a partial temp file; never a partial final name because the final name is created only by `link()` after the temp file is complete |
| partial/truncated final file after power loss | POSSIBLE on some filesystems even after link and sync; recovery must treat a verified-looking name with bad content as corruption |
| low storage | writes can fail mid-way; every step checks success; free-space check before writes (section 12) |
| read-back verification after a write | reads through the OS (page cache): it proves the content is logically correct as seen by the process, NOT that it reached physical storage; it never substitutes for crash testing on devices |
### 7.2 Exact transaction ordering (single writer; reference ordering for variant C1; PENDING DR-30, see 7.6)
This ordering is the REFERENCE for variant C1 (plain LTR and plain counter). Variant C0 omits steps 1 and 11. Variant C2a (sealed LTR, plain counter) adds the LTR's encryption to k (3.6.3). Variant C2b is retired. State names: M(k) = committed manifest generation k; N(id,g) = note file generation g; T = temporary file; LTR = anchor record `{store_id, manifest_gen, manifest_file_sha256}` where it exists; C = the plain invocation counter record.
Start state for a save of an existing note: committed M(m), N(id,g) referenced by M(m), LTR.manifest_gen = m, LTR hash = sha256(M(m) file).
| Step | Operation | Persistent effect after the step | Authorization check |
|---|---|---|---|
| 0 | free-space, limit and rate checks; the writer gate (3.7); acquire the single-writer lock | none | token + (private) grant |
| 1 | RESERVE: persist C = C + k before ANY encryption (k per 3.6.3: save/create/convert 2, delete 1 in C1; 3 and 2 in C2a); confirm per 3.6.4 step 3 (durability level required by the owner); abort if the write fails, cannot be confirmed, or the counter is COUNTER_UNKNOWN | C raised by k (an overcount on failure IF the reservation was durable; otherwise the counter state is uncertain, 3.6.4) | token |
| 2 | seal the note file; create `n/<rand>.tmp` T1 in the final directory; write | T1 partial | token |
| 3 | flush/sync T1 | T1 complete (durability not guaranteed by the platform) | - |
| 4 | CHECK token and grant | none | token + grant |
| 5 | FINALIZE with P-NOREPLACE: `link(T1, n/<id>.<g+1>.rnv)` (EEXIST = COLLISION: abort, RECOVERY_REQUIRED, nothing replaced); directory sync; `unlink(T1)`; directory sync | N(id,g+1) exists, unreferenced (a crash between link and unlink leaves T1 as a TEMP-DUPLICATE) | token + grant (immediately before the link) |
| 6 | read back N(id,g+1): parse, claims equal expectations, AEAD with AAD from the NEW expectation, schema, compute file_sha256 | none | token |
| 7 | build manifest m+1: entry updated (gen g+1, sha), `prev_manifest_sha256` = sha256(M(m) file), same store_id; seal; write `m/<rand>.tmp` T2; flush/sync | T2 complete | token |
| 8 | CHECK token and grant | none | token + grant |
| 9 | FINALIZE with P-NOREPLACE: `link(T2, m/manifest.<m+1>.rnv)`; directory sync; `unlink(T2)`; directory sync | COMMIT POINT = the successful link: M(m+1) exists and is the newest manifest | token + grant (immediately before the link) |
| 10 | read back M(m+1): AEAD with expected generation m+1, store_id from the anchor, chain equals sha256(M(m)), entries equal the intended content | none | token |
| 11 | variants with an anchor: update the anchor to `{store_id, m+1, sha256(M(m+1))}` (C2a: this is a sealed write whose invocation was reserved in step 1) | anchor equals M(m+1) | - |
| 12 | report SAVED to the UI (only here) | none | - |
| 13 | deferred cleanup per 7.5: prune manifests beyond retention, then unlink superseded files that no retained manifest references; failures are ignored and retried | fewer files | - |
Delete: no note file; step 1 with k = 1 (C1) or 2 (C2a), manifest with a tombstone (7-12). Create: reserved id, g = 0 to 1, entry added. Convert (either direction): requires a NEW verification, then the save path with the visibility expectation changed. Initial vault creation: 4.2.3. First-observation adoption and any recovery action that encrypts reserve first (3.6.3).
Why the anchor is written last: it is written only after the manifest read-back, so a crash can never leave it AHEAD of the newest manifest. An anchor ahead of the newest manifest is therefore never a crash artifact: it means rollback, deletion or tampering. The only crash-produced skew is the anchor exactly ONE behind with a verifying hash chain, which recovery repairs.
DR-30 status: PENDING (ordering and recovery are a proposal). Platform limits stay as in 7.1: link/unlink/flush durability on power loss is not proven; an uncertain step is handled by the recovery algorithm, never assumed successful.
### 7.3 Every crash and failure outcome
Notation: "committed" = the newest verified manifest the vault will use; "ahead orphan" = a note file with generation above the committed entry; "TEMP-DUPLICATE" = a temp-pattern file whose bytes equal a referenced final file; quarantine uses opaque names. Counter C: ASSUMING the reservation was durably persisted before encryption (3.6.4; if that is not demonstrated the counter state is uncertain, the vault fails closed and the C columns below do not hold), a reservation can only overcount.
| Interrupted at | On disk | Anchor | C | Committed manifest | Recovery action | User sees | Data loss possible |
|---|---|---|---|---|---|---|---|
| before 1 | unchanged | M(m) | C | M(m) | none | save failed / retry | no |
| 1 (reserved, nothing encrypted) | unchanged | M(m) | C+k | M(m) | none; counter overcounts by k | retry | no |
| 2 partial T1 | partial T1 | M(m) | C+k | M(m) | T1 moved to quarantine | not saved | the unsaved edit only |
| 3 T1 complete | complete T1 | M(m) | C+k | M(m) | T1 quarantined unopened (no safe expectation for a temp file) | not saved | the unsaved edit |
| 5 after link, before unlink | final N(id,g+1) and T1 (same bytes) | M(m) | C+k | M(m) | N is an ahead orphan: authenticate per 4.2.5; T1 is a TEMP-DUPLICATE: quarantined | not saved; maybe "recoverable edit" | only if the user declines the restore |
| 5 after unlink | N(id,g+1) unreferenced | M(m) | C+k | M(m) | ahead orphan per 4.2.5 | same | same |
| 6/7 before T2 | same as 5 | M(m) | C+k | M(m) | same | same | same |
| 7 partial or complete T2 | N(id,g+1) ahead orphan + T2 | M(m) | C+k | M(m) | N per 4.2.5; T2 quarantined | same | same |
| 9 after link, before unlink | M(m+1) and T2 (same bytes) | M(m) | C+k | M(m+1) if it verifies | verify M(m+1) (AEAD with expected gen m+1, chain to the anchor hash, schema/consistency); valid => committed, anchor advanced; T2 is a TEMP-DUPLICATE: quarantined | the edit is present although SAVED was never shown | no |
| 9 after link, M(m+1) fails ANY check (torn file, AEAD, chain, consistency) while M(m) is valid | bad M(m+1) | M(m) | C+k | none trusted | RECOVERY_REQUIRED IMMEDIATELY. No automatic fallback to M(m). After fresh verification and confirmation the user may adopt M(m); the bad M(m+1) is then moved to quarantine (retained, not deleted) so its name is free for the next commit; N(id,g+1) is quarantined | recovery screen | the unacknowledged edit unless restored from quarantine |
| 10 done, 11 not done | M(m+1) verified | M(m) | C+k | M(m+1) | anchor is exactly one behind with a verifying chain: advance it | the edit is present | no |
| 11 mid-write (Hive) | M(m+1) | old, new, or unreadable | C+k | M(m+1) | old: advance; new: nothing; unreadable: treated as absent, FIRST OBSERVATION (4.2.4) | maybe an adoption prompt | no |
| 11 done, 12 not shown | complete | M(m+1) | C+k | M(m+1) | none | edit present | no |
| 13 interrupted | extra superseded files or old manifests | M(m+1) | C+k | M(m+1) | cleanup retried; never touches a file referenced by a retained manifest | none | no |
Non-crash failures: P-NOREPLACE finds the destination already present (EEXIST) => abort, RECOVERY_REQUIRED (inconsistency), nothing replaced; the capability probe fails or `link` is unsupported => the vault refuses to enable, no fallback to `File.rename`; step 6 read-back mismatch => abort, quarantine N(id,g+1), report failure (the reservation is not refunded); step 10 mismatch or error => "save uncertain": run the recovery algorithm now and report its result, never SAVED; ENOSPC at 2, 5, 7 or 9 => abort, previous state intact, partial T quarantined; authorization or writer-gate failure => abort, nothing further written; lock at any step => same.
### 7.4 Recovery algorithm at unlock (runs before any list or read; nothing is deleted or overwritten; R2-R3 are written for variants with an anchor (C1/C2a); variant C0 uses 4.2.4 instead)
R1 read the anchor and C; list the vault directories; names not matching the fixed patterns are quarantined unopened.
R2 vault state: no directory and no anchor => NEW_VAULT; anchor present and no directory => VAULT_MISSING => RECOVERY_REQUIRED; directory present and anchor absent => FIRST_OBSERVATION required (4.2.4), INCLUDING an empty verifying M(1): no automatic anchor completion exists.
R3 choose the committed manifest. The expected generation for opening a manifest always comes from the anchor (m or m+1), never from the file name or header.
 a) If M(m+1) EXISTS: verify it (AEAD with expected generation m+1, chain equal to the anchor hash, schema and consistency rules M1-M6). Valid => COMMITTED(m+1); advance the anchor. Invalid in ANY respect (authentication, hash chain, consistency) => RECOVERY_REQUIRED immediately; the algorithm NEVER falls back to M(m) in this condition.
 b) Only if M(m+1) does NOT exist: M(m) must exist, verify, and its hash must equal the anchor hash => COMMITTED(m); otherwise RECOVERY_REQUIRED.
 c) Any manifest above m+1 => RECOVERY_REQUIRED. A newest manifest below m (and neither a nor b) => ROLLBACK_SUSPECTED => RECOVERY_REQUIRED.
 d) No verifying candidate => RECOVERY_REQUIRED. The store is never treated as empty and nothing is created over it.
R4 (note files are authenticated only per 4.2.5; no header value is an expectation) with the committed manifest, classify every file (notes: referenced and verifying = OK; referenced and missing = MISSING; referenced and failing hash/AEAD = INCONSISTENT; unreferenced with generation above the entry = AHEAD_ORPHAN; unreferenced and referenced by a retained manifest = EXPECTED_SUPERSEDED, kept; temp-pattern file whose bytes equal a referenced final file = TEMP-DUPLICATE; other unreferenced = QUARANTINE; file for a tombstoned id with gen <= last_gen = RESURRECTED, quarantine; other temp files = quarantine). MISSING and INCONSISTENT rows show UNREADABLE with reviewed options (restore the predecessor if it verifies against a retained manifest, or acknowledge loss: file to quarantine, entry tombstoned).
R5 RECOVERY_REQUIRED and FIRST_OBSERVATION actions each need fresh verification plus explicit confirmation: adopt a previous verified manifest (the failed newer manifest is moved to an opaque quarantine name, retained, never deleted or silently overwritten, so its original name is free; NAMING-COLLISION HANDLING: if the move cannot be completed the next commit's no-replace finalization refuses on EEXIST and recovery stays required); accept an AHEAD_ORPHAN authenticated per 4.2.5 as a reviewed restore through a normal commit; acknowledge loss; export or purge a quarantine item. First-observation adoption is labelled "first observation, no rollback verification".
```
 [START unlock] -> read anchor, C, list dirs
   no dir & no anchor ..... NEW_VAULT            anchor & no dir ..... VAULT_MISSING -> RECOVERY_REQUIRED
   dir & no anchor ........ FIRST_OBSERVATION (explicit; also for an empty verifying M(1); never auto-completed)
   dir & anchor:
        M(m+1) exists? yes -> valid? yes: COMMITTED(m+1), advance anchor
                                     no : RECOVERY_REQUIRED   (NO fallback to M(m))
                       no  -> M(m) verifies against the anchor? yes: COMMITTED(m)   no: RECOVERY_REQUIRED
        manifest above m+1 .... RECOVERY_REQUIRED     below m ....... ROLLBACK_SUSPECTED -> RECOVERY_REQUIRED
   COMMITTED -> classify files -> OK | UNREADABLE | AHEAD_ORPHAN | TEMP-DUPLICATE | EXPECTED_SUPERSEDED | QUARANTINE
```
### 7.5 Retention and removal (owner message)
Retain the committed manifest and previous verified manifests (DR-08, proposed 3 total). A superseded or deleted note file is never
removed while any retained manifest references it. Best-effort removal only after no retained manifest depends on the file: first prune
the oldest manifest beyond retention, then unlink unreferenced superseded files. Everything unexpected goes to quarantine. A deleted note's
ciphertext stays on disk up to the retention window. No physical secure deletion from flash is claimed; removal is an unlink.

### 7.6 Variants and their interactions for Phase 6C review (nothing here is decided; C2b is retired)
Variants carried: C0 = no anchor and no counter; C1 = plain Hive anchor (LTR) and plain counter record (the 7.2 reference ordering); C2a = sealed LTR with a plain counter (needs a new record kind and an explicit NEK-scope revision). C2b (sealed LTR and sealed counter) is REJECTED / RETIRED by the owner and is not a production option; its windowed self-reservation design is historical material only. Choosing among C0, C1 and C2a is not inferred from that rejection.
C0 is INELIGIBLE FOR PRODUCTION PERSISTENCE. It has no anchor and no counter, so under the current random-nonce design it has no per-key invocation-budget control at all; random nonces alone do not make it production-eligible, and it could become eligible only if DR-09 supplies an approved and defensible per-key invocation-budget policy. It remains useful as a minimum for isolated, test-only code.
C1 and C2a are PROPOSED variants subject to: counter durability (3.6.4, UNVERIFIED), counter rollback and missing/corrupt state (3.6.5, 3.6.6), recovery behaviour (7.3, 7.4), actual device evidence, and the global per-key nonce budget (3.5, 3.8). C1's local counter is not tamper-resistant and not globally authoritative. C2a's sealed anchor adds tamper evidence for the anchor only and is subject to DR-14 review of the key hierarchy, the seal count, counter accounting, transaction ordering, recovery, rollback, circular dependencies and crash consistency; it is NOT approved because C2b was retired.
| | C0 | C1 | C2a |
|---|---|---|---|
| Production eligibility | INELIGIBLE | PROPOSED, pending DR-09/14/30 | PROPOSED, pending DR-09/14/30 |
| Counter reservation (step 1) | none | plain record, reservation before any encryption, durability UNVERIFIED | same |
| Invocations per save / delete / initial creation (first attempt) | 2 / 1 / 1 | 2 / 1 / 1 | 3 / 2 / 2 (the sealed anchor adds one) |
| Anchor update (step 11) | none | plain record, last | sealed record, last (its invocation is inside k) |
| New persistent records | none | 2 Hive records | 1 Hive record + 1 sealed record |
| New record kinds | none | none | yes (own approval, DR-19) |
| NEK scope change | none | none | yes (DR-27 revision) |
| Detects | tampering, swap, mixed sets, single-file revert, authenticity (NEK) | C0 plus a manifest older than this device's mark while the record survives | C1 plus silent forgery of the mark |
| Does not detect | any restore of an older consistent manifest; no rollback verification claimed | whole-app-data restore; root edits; replay | replay of an older sealed record; whole-store restore |
| Recovery states that exist | NEW_VAULT, FIRST_OBSERVATION, RECOVERY_REQUIRED, UNREADABLE | adds ROLLBACK_SUSPECTED, VAULT_MISSING, anchor advance | same as C1 |
| Crash rows affected (7.3) | counter and anchor rows vanish | all rows as written | all rows; one more encryption and write |
| Depends on Hive durability | no | YES | YES |
| Approvals needed | DR-30 (and DR-09 for any production use) | DR-14, DR-09, DR-30 | DR-14, DR-09, DR-30, DR-19, DR-27 revision |
Interactions: DR-09 and DR-14 are coupled through k and through what the anchor is; DR-14 and DR-30 are coupled because "anchor written last" has meaning only with an anchor; DR-30 and DR-09 are coupled because the reservation precedes every encryption. Stated non-assumptions: Hive write durability is NOT assumed; a global per-key counter does NOT exist and is not assumed (N1 and the writer gate, 3.6/3.7, are the policy, and 3.8 shows they are not a global cryptographic guarantee); link/unlink/flush power-loss durability is NOT assumed (6.1a, 7.1).
Questions for the 6C review: choose among C0 (test-only), C1 and C2a; accept or reject the Hive durability dependency and define its test; decide the reservation primitive (3.6.4), the commit-rate limit, the threshold behaviour and the COUNTER_UNKNOWN reseed value (DR-09).

## 8. Rollback and freshness
| Mechanism | Detects | Does not detect |
|---|---|---|
| AEAD with trusted AAD | modified file, swapped note, relabelled kind/visibility, wrong store | any replay of an old valid record |
| Authenticated manifest + chain | single-file revert (hash/gen mismatch), swapped, missing or extra files, resurrected deletions, mixed old/new sets within a snapshot | restoring a complete older consistent set |
| LTR high-water mark (device-local; variants C1/C2 only, PENDING DR-14) | manifest rolled back below this device's own mark while the LTR survived | whole-app-data restore, root edits of the LTR, first observation |
| Android backup/restore | prevented by allowBackup=false and exclusions | if enabled, it would restore files AND the Hive box together |
| Root snapshot | nothing | restores everything the attacker chooses |
| Multiple devices | each device keeps its own mark; marks are not shared | a device that never saw the newer state |
Options evaluated (security / availability / complexity / recovery / residual):
1. Accept and document whole-store rollback: no benefit, no cost; residual: undetected full restore. RECOMMENDED now.
2. Device-local high-water mark (LTR): detects partial restores and single-file reverts; false alarms if the Hive box is cleared (adoption flow);
   low complexity; residual as above. RECOMMENDED with the claim limits below.
3. Signed append-only audit log: strong against some replays if stored where the attacker cannot rewrite it; needs signing-key management and a
   separate trusted store; large new scope; no demonstrated need. NOT recommended without a threat-model reason.
4. External trusted freshness service: real anchor but a new server, privacy and availability dependency. NOT recommended for a local-first app.
5. Future hardware-backed counter: Android Keystore has no monotonic counter API; any counter would be app-managed. NOT proposed; needs its own
   threat model (backup/restore, root, key invalidation, StrongBox availability, factory reset) and device evidence first.
FINAL CLAIM: Rocen detects tampering with, swapping of, and single-file or mixed-set reversion of vault files, and a manifest older than the
device's own recorded high-water mark. Rocen does NOT detect restoration of a complete older vault together with its local state, does not
detect staleness on first observation, and offers no protection against an attacker who can write both the vault and the Hive box.

## 9. Multi-device and GitHub synchronization
Facts: the product-level multi-device mode is "ABORTED FOR CURRENT RELEASE - BLUEPRINT ONLY" (security/MULTI-DEVICE.md); the cryptographic
architecture still requires one shared MK across restores and per-device wrapper tiers; `github_backup_service.dart` has remote note-file
read functions and fast-forward-checked writes; `database.dart` has no persistence. GitHub stays optional: a local-only account never contacts
GitHub and vault code has no network imports (static test).
Relationship: the local vault is the at-rest store. A remote copy is a DIFFERENT SEAL of the same plaintext. The local envelope binds a
device-local `store_id`; a second device has a different `store_id`, so the same bytes cannot be shared. Option S1 (recommended): on push,
open locally and re-seal with a distinct sync context and an AAD built from remote expectations (noteId from the listing path, recordType from
traversal, generation from the local trusted baseline) without `store_id`; on pull, open under those expectations, then re-seal into the local
vault. Cost: extra crypto, per-envelope nonce budget doubled, new AEAD context string (needs approval). Option S2: one account-level vault id
shared across devices and used instead of the local store_id: needs trusted distribution of that id (new remote metadata) and a second
identifier, which the owner asked not to introduce without a demonstrated need. Recommendation: S1; keep the parser scope-aware so 6I does not
change the local format. (DR-10)
First-sync categories for a remote note (frozen architecture v4/v5/v6; nothing becomes trusted merely because it was needed to attempt decryption):
formatVersion, algorithmId: untrusted claims used only to choose a parser, and authenticated through AAD; keyVersion: inert; recordType and noteId:
taken from Rocen's own traversal/listing decision, not from the payload; generation: used to attempt this decrypt and adopted as the local baseline
only after success, labelled "first observation, no rollback verification". Cases: (1) new install receives a remote note: first observation; (2) remote
note without local baseline: same; (3) local manifest missing: RECOVERY_REQUIRED, never "everything is new"; (4) local manifest corrupt: same;
(5) note file without manifest entry: quarantine (local) or first observation (remote import, explicit); (6) manifest entry with missing file: MISSING;
(7) a newer generation seen earlier: remote lower than local mark = rollback detected, refused and surfaced; (8) same MK on several devices:
each keeps its own marks; (9) restored from Android backup: disabled by policy; if it ever occurs the local marks are stale, first observation applies;
(10) new device by recovery phrase: obtains the MK through the existing recovery flow, creates its own empty local vault, never a second MK
(Stage 2 one-MK invariant), and notes arrive as first observation. A missing local authority or vault never means the remote is empty or that new
account creation is safe. Password change on one device: wrappers re-made, MK, NEK unchanged, no re-encryption (existing Stage 8 design).
Partial sync, concurrent updates and conflicts: fast-forward CAS on the remote; conflicting generations produce a conflict copy decided in 6I.
Remote deletion: GitHub cannot attest that a deletion should stay deleted (original "remaining risk" #2); remote deletions never delete local data
automatically. Remote corruption or unknown records: refuse, keep, surface. Device revocation: unsupported without MK rotation; stated limitation.
Unsupported envelope versions: refuse and preserve.

## 10. Media (images, video, thumbnails, temp files): own threat model, DEFERRED to 6H
Current app: media comes from the device gallery (`photo_manager` assets) with an in-memory thumbnail cache; Rocen keeps no media copies.
A. Gallery references only: no app-owned bytes; encrypted record would hold asset ids and metadata (sensitive); permission and missing-asset handling;
   the gallery itself stays plaintext outside Rocen's control.
B. Encrypted app-owned media: bytes encrypted at rest with authenticated chunked encryption (per-file key, option C in 5.3; the current dependency set has
   no vetted streaming AEAD, so a library decision is a prerequisite), encrypted persisted thumbnails (or none), playback design, cleanup on lock/background,
   crash residuals, backup exclusion.
Video: `video_player` needs a file path or URL, so playback of encrypted video implies either a decrypted temporary file (app-private, random name, unlinked
on stop/lock/background, swept at start; a crash can leave plaintext; deletion does not guarantee physical erasure from flash) or a native
decrypting data source (new native code and attack surface). Recommendation: defer media; if needed first, option A; option B only after a separate approved
design. The media gate stays disabled.

## 11. Legacy data and clean cutover
Evidence: (1) the architecture directive (v4 section 6, v5): developer is sole user, no real notes or GitHub data, NO migration, clean cutover, versioning kept
for the future; (2) IMPLEMENTED (source read): `CleanCutoverReset.run` deletes `rocen_captures_box` and `rocen_todos_box` from disk and removes obsolete settings keys
at first start, hard-failing startup if it cannot; (3) `main.dart` opens only `rocen_settings_box`. Conclusion: the original clean-cutover requirement controls and is
already implemented; the interim "detect-only" legacy proposal is moot for those boxes. Remaining risk: that reset deletes without user consent, which matches
disposable development data but would be destructive if any distributed build stored real data. DR-13 asks the owner to confirm no such build exists; if one does, a
separate explicit migration design (consent, validation of every resulting record, rollback) is required before the cutover code ships. Never: silent import,
silent deletion beyond that cutover, treating corrupt data as empty, overwriting a vault with an empty one, claiming migration success before verifying each record.

## 12. Limits (PROPOSAL unless marked APPROVED; enforcement before allocation, parsing, encryption or writes)
| Field | Proposed limit | Evidence / rationale | Enforcement | Owner approval |
|---|---:|---|---|---|
| Note plaintext content | 1,048,572 B (bucket 1 MiB) | APPROVED (owner); equals `SessionNoteCipher.maxPlaintextBytes` | UI, vault, cipher, parser | approved |
| Note title | 256 UTF-8 B | APPROVED (owner) | schema validation | approved |
| Padding bucket | 1,024 B | APPROVED (owner) | encoder | approved |
| Notes+tombstones | 10,000 combined | APPROVED (owner) | vault before create | approved |
| Manifest padded size | 2,097,152 B | APPROVED (owner), proved by worst case 2,040,832 | parser, cipher path, vault | approved |
| Total vault storage | 256 MiB ciphertext | PROPOSAL: 10,000 x 1 MiB is 10 GiB, unrealistic on phones | vault before write | needed |
| Free-space reserve before a write | 2 x record size + 4 MiB | PROPOSAL: temp + final + manifest | vault | needed |
| Temp files | 2 in flight (single writer), each within kind cap, created in the final file's directory | PROPOSAL | vault | needed |
| Quarantine | 5,000 files and 64 MiB; beyond that vault becomes read-only recovery (never deletes) | PROPOSAL | vault | needed |
| Journal (if approved) | 5,000 items, 2 MiB | PROPOSAL; same worst-case test | parser | needed |
| Concurrent operations | 1 writer, readers serialized with it | PROPOSAL (simplicity, lock safety) | vault queue | needed |
| Decrypted in memory | one note at a time (~1 MiB plus UI copies, a few MiB worst case) | PROPOSAL; Dart copies are not erasable | UI/provider design | needed |
| Remote payload (sync) | decided in 6I; base64 of a 1 MiB record is ~1.4 MB: GitHub API size behaviour NOT verified here | | | needed in 6I |
| Chunk and media size | not proposed until 6H | | | n/a |
Recovery performance: unlock verifies one manifest (<=2 MiB) and stats files; hashing of all files is on demand and lazy per open.
Strict JSON limits: manifest and note JSON use the size and depth bounds of `strict_json.dart` principles (reject before decode), but its current
public surface is authority-document specific, so a vault-specific strict parser with the same discipline is required (6B).

## 13. Authorization and session boundaries
Verified in source (`session_note_access.dart`): per-note grants bound to (note id string 16-64 chars of [A-Za-z0-9_-], purpose in {read, write, delete, convert}),
60 s idle, 5 min absolute, one active grant, monotonic clock, back-off and lock after five consecutive failures (counter in memory only, not reset by lock/unlock),
credential-change guard, token and generation rechecked after every await, grant dies on lock/epoch/key-generation/password change/expiry/revoke/new grant. The source labels
these "approved (owner decisions D1-D4, D10; Appendix 50)"; the decision documents are unavailable, so the numeric values are treated as implemented behaviour that
the owner should re-confirm (DR-15); D6 limits are explicitly provisional in source.
Required sequences (the data-access layer enforces each; a button or dialog is never the boundary):
1 Open NOTE: no authentication; shows the section. 2 List: needs session token; returns opaque rows (manifest only). 3 Open normal note: token; decrypt;
screen protection. 4 Open private note: token + grant(id, read). 5 Step-up: fresh password check minting a grant for that exact id. 6 Success: grant minted,
failure counter reset. 7 Decrypt: AAD from manifest expectations; plaintext only inside `NotePlaintext`. 8 Edit: grant(id, write) for private. 9 Save: grant
rechecked immediately before each no-replace finalization (link). 10 Switch notes: dispose previous plaintext, revoke or let grant expire; other id fails `requireGrant`. 11 Backgrounding:
the existing lifecycle lock applies; clear presentation state. 12 Lock: epoch invalidated, grants destroyed, in-flight vault work fails at its next check and returns
nothing; protected container disposed. 13 Failed decryption: typed error, no partial plaintext, vault remains read-safe. 14 Corrupt record: UNREADABLE row, recovery
options. 15 Stale authorization: rejected at the boundary. Creation of a private note follows the owner's Section 17 workflow: reserve random id, verify the account
password for that exact id, mint the grant bound to that id and purpose, create using that grant, reject use with another id; conversions in both directions require
a fresh verification and consume the grant. Plaintext lifetime: see 13.1; no zeroization of Dart strings, UI copies or runtime copies is claimed.
Screen protection is mandatory and fail-closed on every screen that displays note plaintext (creation, edit, read, normal-note lists that show titles/previews).
Note encryption does NOT use `crypto_isolate.dart` (the cipher calls AES-GCM directly), so the open audit finding on plaintext buffers in that isolate (item 15)
stays separate and open; it applies to password and key-wrap inputs.

### 13.1 Realistic Dart memory-lifecycle guarantees (r4 correction 1)
Dart is garbage collected; the VM may move, copy or retain objects, and Flutter, the IME, the OS and the `cryptography` package keep their own buffers. Rocen therefore GUARANTEES only the following, and CLAIMS NOTHING ELSE:
G-M1 Byte buffers that Rocen code itself allocates and holds (the decrypted padded inner buffer inside `NotePlaintext`, the leased NEK copy, the intermediate list returned by the cipher) are overwritten with zeros in a `finally`/on `zero()`/at lock, best effort,
 and the reference is dropped. This is what the source does today (`NotePlaintext.zero()` overwrites and releases; `_NekLease.dispose()` zeroes; the cipher zeroes the package's plaintext list after copying). It can be tested by retaining the buffer reference.
G-M2 Plaintext is converted to a Dart `String` only at the UI boundary (editor, row, preview) and for the minimum time; the vault API returns bytes, never strings, and never logs them.
G-M3 On lock, background, or leaving a note: editor controllers are cleared and disposed, provider state holding plaintext is disposed with the protected container, references are released so the objects become eligible for collection.
G-M4 No persistent plaintext caches: no title cache, search index, thumbnail or preview store is kept on disk for notes; in-memory search exists only for the unlocked session.
G-M5 Avoidable copies are avoided by design (views instead of `sublist`, decode once, no `toString`/interpolation of content, no logging), so there are fewer residual copies.
NOT guaranteed: that no plaintext remains in memory after lock; erasure of `String` contents (immutable); erasure of copies made by GC relocation or earlier copying; erasure of buffers inside `package:cryptography`, Flutter text layout, the IME, accessibility services, the clipboard or the OS;
protection from a memory dump of a running process (the root/debugger attacker is outside the model); anything about swap or core dumps. The key-material limitation is documented in source as D14. Tests assert G-M1 to G-M5 (a buffer retained by the test reads all zero
after `zero()`; controllers disposed; static no-logging and no-cache checks); no test or document may say "plaintext is zeroed" without this scope.
| Item | Allocated by | Cleanup | Guaranteed | Not guaranteed |
|---|---|---|---|---|
| NEK lease copy | cipher | `dispose()` in `finally` | overwritten at operation end | package-internal copies |
| decrypted inner buffer / `NotePlaintext` | cipher | `zero()` by the vault/caller; at lock | overwritten, reference dropped | earlier GC copies |
| list returned by the package | package | cipher zeroes it after copying | overwritten | package-internal copies |
| title/body `String` | UI/provider | controller dispose, provider dispose | references released | the characters stay until collected and overwritten |
| password String (typed) | UI | controller clear/dispose | references released | same |
| row labels for normal notes | UI | cleared on lock | released | same |

## 14. Stage 5 dependency register and integration rule (r4 correction 8)
Stage 5 is NOT approved (STAGE-5-COMPLETION-STATUS-2026-10-18.md: "STAGE 5 STATUS: NOT APPROVED"). Its items are DEPENDENCIES TO VERIFY, not assumptions.
| ID | Stage 5 item (source ledger row) | State today | Why Stage 6 depends on it | Blocks |
|---|---|---|---|---|
| S5-1 | Activation readiness trust boundary (ledger 4) | OPEN: `ProtectedSessionResources` publicly constructible; `markReady()`, `registerSessionResource`, `reportProtectedRootReady` public; ~13 tests use a fabricating helper | the vault trusts the manager-issued token/epoch; a forgeable readiness boundary undermines the token that gates every vault call | 6D integration, 6E |
| S5-2 | Real `SettingsScreen` sensitive-controller lifecycle tests (5) | OPEN, not executed | note editors need the same lifecycle proof for G-M3 | 6E |
| S5-3 | Branch/bootstrap Settings flow test (7) | OPEN | first-device and authority states precede vault creation | 6D |
| S5-4 | Schema/writer round trips and the 80 historical failures; full serial suite (6, 9) | PARTIAL / NOT EXECUTED | no evidence base for any new code | 6C acceptance onward |
| S5-5 | Screen-capture policy device evidence (8) | Dart policy fail-closed; native FLAG_SECURE handler exists; device evidence MISSING | mandatory screen protection on every plaintext screen | 6D, 6E |
| S5-6 | `allowBackup` and backup rules (H-6) | OPEN, no attribute and no rules | backup/transfer could copy the vault and LTR | 6D, 6E |
| S5-7 | ProGuard rules 0 bytes with minify on; release build failed in Gradle (S-1, 9) | OPEN | no release evidence | 6E |
| S5-8 | Hive boxes unencrypted (H-1) | OPEN. PROPOSED treatment: leave non-note Hive data unencrypted, PENDING explicit owner risk acceptance (not accepted) | the anchor and the counter are plain non-secret Hive records; notes are NOT in Hive | none for the note gates if the owner later accepts the risk (DR-14) |
| S5-9 | Stable `deviceId` in shared `password_state.json` (P-1) | OPEN, owner decision | sync identity privacy | 6I |
| S5-10 | Missing-state policy undocumented/untested (3.3) | PARTIALLY FIXED | "missing local authority is never an empty remote" rules and first-sync | 6D (vault creation requires an authority), 6I |
| S5-11 | Adversarial matrix gaps: stale permit, competing first-device create, state change during KDF (3.T) | PARTIAL | lock/stale handling the vault relies on | 6D |
| S5-12 | Recovery/association/publication semantics (3.1-3.9) | SOURCE FIX PRESENT, RUNTIME UNVERIFIED | same-MK multi-device and recovery behaviour; also the reliable "created here versus restored here" origin fact that writer designation (3.7 W1) needs | 6D (writer origin), 6I |
| S5-13 | Independent verification (10) | self-review only | required for the first gate flip | 6E |
| S5-14 | Root-check null path (audit #3) | source fix present in this snapshot, UNVERIFIED | not risk-acceptable per the owner | 6D |
INTEGRATION RULE (binding on this design; DR-32 approved with change): (1) 6B and 6C produce pure/test-only code that production code cannot reach: static tests forbid imports of vault files from `lib/main.dart`, `lib/features/**` and any provider, and forbid dependence on the public activation-readiness APIs; the vault receives only a manager-issued `SessionAuthorizationToken`.
(2) No production code path may construct or call the vault until S5-1, S5-4, S5-5 and S5-6 are CLOSED-VERIFIED and 6D acceptance passes. (3) S5-2, S5-7 and S5-13 must be CLOSED-VERIFIED before the first persistence gate flips (6E). (4) S5-3, S5-10, S5-11, S5-12 and S5-14 must be CLOSED-VERIFIED before 6D acceptance. (5) S5-9 gates 6I only. (6) A Stage 5 item that changes the session boundary after the vault was designed reopens this register; the design is not retro-fitted silently.
(7) Owner acceptance of a residual risk is NOT verification evidence and can never satisfy a gate that requires verification; no gate accepts "dispositioned in writing" in place of closure with evidence. Stage 6 does not fix Stage 5 items and does not expand into Stage 5 work.
### 14.1 Evidence classification (DR-32 as approved with change)
A written owner disposition records acceptance of a known limitation; it is NOT evidence that the control was independently verified and must never be presented as such. Every Stage 5 item carries exactly one classification, and no unresolved requirement may be silently reclassified as complete:
CLOSED-VERIFIED (closed with verification evidence: tests/builds/devices/independent review recorded against a stated snapshot) | ACCEPTED-RESIDUAL-RISK (owner accepted in writing a stated residual risk and its consequences; the control is NOT claimed verified) | DEFERRED (requirement postponed to a named later phase) | UNRESOLVED-DEPENDENCY (security dependency still open) | NOT-TESTED (no execution evidence exists).
Classification today. EVERY item carries EXACTLY ONE classification; no item is CLOSED-VERIFIED and the owner has accepted no residual risk in writing:
| ID | Classification (exactly one) | What would change it |
|---|---|---|
| S5-1 activation readiness boundary | UNRESOLVED-DEPENDENCY | source change by the Stage 5 owner plus tests and independent review |
| S5-2 Settings sensitive-controller tests | NOT-TESTED | real widget tests executed |
| S5-3 bootstrap Settings flow test | NOT-TESTED | test executed |
| S5-4 historical failures / full serial suite | NOT-TESTED | full suite executed on a recorded snapshot, failures explained |
| S5-5 screen-capture device evidence | NOT-TESTED | device procedure and results recorded |
| S5-6 allowBackup and rules | UNRESOLVED-DEPENDENCY | manifest/rules plus per-API-level verification |
| S5-7 ProGuard rules (0 bytes with minify on) and the failed release build | UNRESOLVED-DEPENDENCY | non-empty reviewed rules and a release build run with evidence (the missing execution is part of the evidence, not a second classification) |
| S5-8 unencrypted Hive (non-note data) | UNRESOLVED-DEPENDENCY | encryption; or an explicit owner risk acceptance of the PROPOSED treatment (leave non-note Hive data unencrypted), which would move it to ACCEPTED-RESIDUAL-RISK and never to verified; no such acceptance has been given |
| S5-9 deviceId in shared state | DEFERRED (to 6I) | owner decision in 6I |
| S5-10 missing-state policy | UNRESOLVED-DEPENDENCY | documented policy plus tests |
| S5-11 adversarial matrix gaps | NOT-TESTED | tests executed |
| S5-12 recovery/association semantics (source fix present) | NOT-TESTED | tests/devices executed |
| S5-13 independent verification | UNRESOLVED-DEPENDENCY | reviewer report |
| S5-14 root-check null path (source fix present) | NOT-TESTED | test executed |
Counts: UNRESOLVED-DEPENDENCY 6 (S5-1, 6, 7, 8, 10, 13); NOT-TESTED 7 (S5-2, 3, 4, 5, 11, 12, 14); DEFERRED 1 (S5-9); CLOSED-VERIFIED 0; ACCEPTED-RESIDUAL-RISK 0. Total 14.
### 14.2 Gate-eligible classifications per required Stage 5 item
Rule: for an item a gate REQUIRES, only CLOSED-VERIFIED qualifies. ACCEPTED-RESIDUAL-RISK never qualifies for a required item. DEFERRED qualifies only for a gate that does not require the item and only with an explicit recorded owner deferral. UNRESOLVED-DEPENDENCY and NOT-TESTED never qualify.
| Item | Required by | Gate-eligible classification(s) | Evidence that supports it |
|---|---|---|---|
| S5-1 activation readiness boundary | G-6D, G-6E | CLOSED-VERIFIED only | source change, executed tests, independent review |
| S5-2 Settings controller tests | G-6E | CLOSED-VERIFIED only | tests executed on the snapshot |
| S5-3 bootstrap Settings flow test | G-6D | CLOSED-VERIFIED only | test executed |
| S5-4 full suite / historical failures | G-6C, G-6D, G-6E | CLOSED-VERIFIED only | full serial suite run with counts and explained failures |
| S5-5 screen-capture device evidence | G-6D, G-6E | CLOSED-VERIFIED only | device procedure and results |
| S5-6 allowBackup and rules | G-6D, G-6E | CLOSED-VERIFIED only | static test plus per-API-level device verification |
| S5-7 ProGuard rules and release build | G-6E | CLOSED-VERIFIED only | reviewed non-empty rules, release build run |
| S5-8 unencrypted non-note Hive data | not required by G-6D or G-6E (notes are not in Hive; the anchor and counter hold no secrets) | CLOSED-VERIFIED, or ACCEPTED-RESIDUAL-RISK after an explicit owner acceptance of the proposed treatment | encryption evidence, or the written acceptance naming its consequences (which is not verification) |
| S5-9 deviceId in shared state | G-6I | CLOSED-VERIFIED for G-6I; DEFERRED for every earlier gate with a recorded deferral | owner decision in 6I |
| S5-10 missing-state policy | G-6D | CLOSED-VERIFIED only | documented policy plus executed tests |
| S5-11 adversarial matrix gaps | G-6D | CLOSED-VERIFIED only | tests executed |
| S5-12 recovery/association semantics | G-6D (writer origin fact), G-6I | CLOSED-VERIFIED only | tests/devices executed |
| S5-13 independent verification | G-6E | CLOSED-VERIFIED only | independent reviewer report |
| S5-14 root-check null path | G-6D | CLOSED-VERIFIED only | test executed |
S5-8 clarification: the treatment is described as "Proposed treatment: leave non-note Hive data unencrypted, pending explicit owner risk acceptance." It is NOT already accepted, it is not evidence of a completed security control, and it satisfies NO required Stage 5 gate (it is not required by G-6D or G-6E; any later acceptance would be ACCEPTED-RESIDUAL-RISK, never verification).
Consequently G-6D and G-6E list their Stage 5 requirements as CLOSED-VERIFIED items; the phrase "closed or dispositioned in writing" does not appear in any gate.
Additional prerequisites for note persistence: Android backup rules with per-API-level verification (allowBackup=false, legacy rules, Android 12+ cloud and device-transfer exclusions); FLAG_SECURE on every note-plaintext screen with device evidence; supported Android API levels declared
(min SDK is the Flutter default here); the no-logging guard and runtime logging tests; independent security review. Limitations that remain by design: no whole-store rollback protection; no first-observation freshness; Dart memory limits (13.1); no physical secure deletion; durability of flush/link/unlink on
power loss unverified; remote deletion integrity unresolved; device revocation unsupported; the seal counter is a tripwire only.

## 15. First-use and public-state NOTE workflow (owner 5.3; DR-33 and DR-34 PENDING final owner decision, recommended directions recorded)
Product requirement: a genuinely new user can open and use Rocen with no password and no GitHub; NOTE provides its real functionality; backup shows as unavailable until GitHub is configured; trying to lock a private note before password setup guides the user to SET and password creation; existing protected notes still require authorization;
existing locked-account data never becomes reachable through the unauthenticated interface.
### 15.1 The conflict, stated plainly
Persistent, encrypted notes need the NEK, which needs an MK, which exists only after the first-device authority is created (password, recovery phrase, wrappers). The architecture forbids plaintext persistence, an improvised key, an alternative MK owner and any authorization bypass. Therefore the product experience "notes that persist before any password" CANNOT be provided under the
present architecture without a new security decision. Opening the NOTE tab without authentication does not mean vault operations work: listing, reading, writing and conversion all need a session (and, for private notes, a grant).
### 15.2 Alternatives for the owner
| | S-A. Session-only scratch notes (recommended) | S-B. Unprotected persistent notes | S-C. Device-only authority created at first launch | S-D. Require setup before using NOTE |
|---|---|---|---|---|
| Pre-password notes | usable, in memory only, explicitly temporary | persist as readable files | persist, encrypted under a key wrapped only by the device keystore | not usable |
| Security | no new key, no plaintext on disk, no bypass; content exposed only in process memory | plaintext at rest for those notes; contradicts "every note is encrypted at rest" and the device-theft model | needs a NEW authority state and a passwordless unlock: changes the master-key architecture and Stage 5 session model (BOOTSTRAP/LOCKED/UNLOCKED); conflicts with "one first-device creation flow with recovery phrase" | none |
| Data loss | scratch lost when the process ends | none | none | n/a |
| Product fit | partial: usable but not saved | full | full | fails the requirement |
| Decision needed | none beyond DR-33/34 | explicit new security decision, new data class "unprotected" | explicit architecture revision (new stage-level decision) | product decision |
Recommended direction (the owner has not made the final DR-33 decision): S-A, with honest labelling ("TEMPORARY: not saved until you set up a password; closing the app discards it"). S-B and S-C are recorded as alternatives that require their own owner decisions; they are NOT recommended and nothing in Stage 6 assumes them.
### 15.3 The eight questions
1. Normal note before password setup: created as a SCRATCH note in a public, in-memory scope; no file, no key.
2. Temporary or persistent: temporary (process lifetime or explicit discard).
3. Encryption and key ownership: none exists, so none is claimed; if persistence were wanted before setup it needs S-B or S-C, each a new decision.
4. Becoming part of the vault: after password setup and first unlock, the user may import scratch notes into the vault by an EXPLICIT action (each becomes a new normal note with a new random id through the normal vault API and its token); never automatic; the scratch copy is discarded only after the commit reports success.
5. Private-note creation or locking: needs an established authority, a session, fresh password verification and a note-specific grant (7.2/13). Before setup the lock action shows a guidance dialog (shared dialog) that takes the user to SET and the password-creation workflow; after setup and unlock the note can be locked/converted.
6. Keeping existing locked-account data separate: scope separation. Vault data (manifest, titles, counts) is encrypted and invisible while locked; the locked view shows only scratch notes plus an "Unlock to see saved notes" entry that reveals nothing about vault contents (no count, no titles). Account state comes from authoritative state (`publicAccountState`: none, locked, corrupt, checking), never from missing files; a corrupt state is not "new installation". Scratch notes are never written into the vault without the explicit import.
7. App closed before setup: scratch notes are lost; the user is told at creation and again on the setup entry.
8. Setup interrupted or failed: existing rules apply (no authority is created over a valid one; partial/corrupt state fails closed and is shown as such); scratch notes stay in memory while the process lives; setup success is explicit. If setup completed but the app closes before unlock and import, scratch notes are lost; the completion dialog says so.
Open sub-decisions (DR-33/34): whether scratch notes are cleared on lock/background (recommended: not on session lock because they are not protected data, but cleared at process end or by explicit discard); whether screen protection applies to scratch notes (they carry no protection claim; owner may still require it); a size and count cap for scratch notes; whether import is per note or all.
Phases affected: 6D/6E (NOTE UI and vault import), the shared-dialog guidance already exists. Required before production NOTE persistence approval: DR-33, DR-34.

## 16. Product-level access policy: individual-resource protection (DR-35 APPROVED WITH CHANGE: option (i))
Approved policy (option (i)): ALL FIVE TABS (NOTE, CLIP, TODO, YEAR, SET) remain accessible without blanket authentication; password setup is NOT a blanket requirement for using the application. TODO, YEAR and CLIP remain SESSION-ONLY (non-persistent) until their respective domain-persistence designs and gates are separately approved. Protected resources stay individually protected. Plaintext persistence and a passwordless device-only authority are NOT authorized. SET shows the COMPLETE Settings interface both before and after password setup. Scratch notes (the recommended direction of DR-33/DR-34, both PENDING) are explicitly TEMPORARY: the product discloses that they are lost when the application process ends unless they were successfully imported into the encrypted vault. Account state is distinguished by authoritative state; the public interface never exposes existing protected data.
| Area | New installation | Existing locked account | Unlocked | Protected resources | Stage 6 phases affected |
|---|---|---|---|---|---|
| NOTE | opens; scratch notes only (temporary, lost at process end unless imported); lock prompts SET | opens; scratch notes only; saved notes hidden behind unlock | vault list with opaque private rows; normal notes decrypt on open; private notes need step-up | each private note (grant per note id); normal notes need the session | 6D, 6E (6B/6C touch no UI) |
| CLIP | opens; session-only until its persistence design and gate are separately approved | same | session-only | items designated protected (future) | 6F, 6G, 6H |
| TODO | opens; session-only until its persistence design and gate are separately approved | same | session-only | none designated yet | 6F, 6G |
| YEAR | opens; session-only until its persistence design and gate are separately approved | same | session-only | none designated yet | 6F, 6G |
| SET | complete Settings screen; SETUP THE PASSWORD | complete Settings screen; UNLOCK ROCEN | complete Settings screen | passwords, recovery phrase, tokens, master keys, privileged operations | existing Stage 5 behavior; 6D screen protection |
Why option (i): persistent TODO/YEAR/CLIP data that is encrypted needs a session (a blanket requirement for that data), while "accessible without a blanket password" with persistence would need plaintext persistence (S-B) or a passwordless authority (S-C); neither is authorized, so those tabs stay usable and session-only and no persistence is built for them until their domain designs and gates are separately approved. Still PENDING: DR-33 (scratch-note lifecycle) and DR-34 (explicit import), DR-05 (domain key plan), and the domain gates (names approved, all false).
This policy applies to every phase from 6D onward and must be re-checked at each phase acceptance.

## 17. Phase 6B readiness inputs and baseline (documentation only; Phase 6B is NOT authorized)
Phase 6B may eventually be considered as an isolated, test-only phase for envelope and AAD primitives, unreachable from production code, with every persistence gate false. The owner will decide separately. Before that decision the following inputs must exist. Missing items are identified as missing; none is invented.
| # | Required input | Status today | Detail |
|---|---|---|---|
| 1 | Exact current application source snapshot | PARTIAL: MANIFEST ONLY | the corrected 124-file application-source manifest and digest `505db45c...51c` are recorded (section 18; the original 145-file manifest, digest `a23337d7...c22`, is preserved as history); the corresponding full source tree was not supplied to the reviewer, and in the session that produced r4.2.2 the modified tree was no longer present, so the manifest is internally consistent and partly cross-checked but NOT independently verified |
| 2 | Matching `pubspec.lock` | MISSING | absent from the package |
| 3 | Flutter SDK version | UNKNOWN | no Flutter SDK was available; not supplied |
| 4 | Declared minimum Android SDK | PARTIAL | `minSdk = flutter.minSdkVersion` (source read earlier); the numeric value is UNKNOWN because it depends on the Flutter version |
| 5 | Supported Android API levels | UNDECIDED / UNKNOWN | DR-17 pending; the owner has not declared them |
| 6 | Relevant dependency versions | CONSTRAINTS ONLY | pubspec constraints: Dart `>=3.2.0 <4.0.0`, `cryptography ^2.7.0`, `hive ^2.2.3`, `hive_flutter ^1.1.0`, `ffi ^2.1.3`, `flutter_riverpod ^2.4.9`, `http ^1.6.0`; RESOLVED versions UNKNOWN without the lockfile; `path_provider` is not a direct dependency |
| 7 | Baseline test commands | PROPOSED, NOT AUTHORIZED TO RUN | `flutter analyze --no-pub`; the focused tests below with `--dart-define=ROCEN_SECURITY_TEST_CHECKPOINTS=true --concurrency=1`; `test/normal_build_checkpoint_isolation_test.dart` WITHOUT the define; the full serial suite excluding the isolation test; the exact define name follows the repository's convention and must be confirmed |
| 8 | Expected baseline acceptance criteria | PROPOSED | analyzer exit 0 with zero errors; every baseline test passes; skipped and failed counts recorded; normal-build isolation passes without the define; results recorded against the snapshot digest with commands, exit codes and elapsed time; any failure explained, not suppressed |
| 9 | Exact Stage 5 tests affecting the session-security library | CANDIDATE LIST, owner to confirm | `session_key_material_test`, `session_security_manager_test`, `session_unlock_service_test`, `session_authorization_gate_test`, `activation_contract_test`, `activation_transaction_test`, `key_ownership_audit_test`, `settings_sensitive_cleanup_test`, `lock_screen_test`, `screen_security_policy_test`, `master_key_manager_test`, `master_key_production_service_test`, `domain_key_derivation_test`, `canonical_encoding_test`, `protected_persistence_gate_test`, `persistent_data_storage_audit_test`, `final_cutover_security_static_test`, `public_shell_navigation_test`, `public_shell_session_transition_test`, `public_shell_screen_policy_test`, `widget_test`, `normal_build_checkpoint_isolation_test` |
| 10 | Source hashes for the exact baseline snapshot | PARTIAL | per-file SHA-256 values are in the corrected manifest (section 18); same caveat as item 1 |
| 11 | Actual execution results | NONE | no analyzer, test, build or device run exists; execution requires a SEPARATE written authorization |
The baseline must include the existing P1-CIPHER tests (`session_note_cipher_test`), the existing P2-ACCESS tests (`session_note_access_test`) and the applicable Stage 5 session-security tests. P1-CIPHER (an existing code and test group) is unrelated to DR-39's P-NOREPLACE primitive. If baseline tests must be executed before Phase 6B, a separate written authorization is required. DR-38 and the 6C decisions need not be marked approved to consider an isolated 6B, but the manifest schema stays OPEN wherever pending writer-authorization (`writer_id`) or storage decisions may affect it. Phase 6B code must not be reachable from production code and must not enable any persistence gate.
## 18. Source snapshot identity and manifest scope
Application source identity: the r4.2.1 application source snapshot is PRESERVED. Application source was not modified in r4.2.2 or r4.2.3: no command of this work wrote to `lib/`, `test/`, `android/` or `pubspec.yaml`, and no new source identity was created by changing documents.
MANIFEST SCOPE CORRECTION (r4.2.3). The r4.2.2 manifest listed 145 files under `lib/`, `test/`, `android/` and `pubspec.yaml`. Twenty-one of them were generated Gradle cache files under `android/.gradle/` (execution history, file hashes, lock and cache indexes). They are build-cache artifacts, not application source or configuration, so they are EXCLUDED from the application-source manifest and inventoried separately in the snapshot file. No generated build output (`android/build/`) was present. Corrected application-source manifest: 124 files, aggregate digest `505db45c98e13c82def31f5285ff4a02809d713a303bfc7289f62820ce25151c`. The original r4.2.2 manifest (145 files, aggregate digest `a23337d71d9ccc32ebf660efe11673478c0a50df50247815c9a7deae00450c22`) and its ZIP (digest `1916c3eda0d11b2c39f95777e0a2a687dc7b848d98c46440ede2d012387b0ea1`) are preserved unchanged as historical evidence. The corrected manifest covers APPLICATION SOURCE FILES ONLY (source and configuration, not build caches, not documentation). Tool-generated files that remain in the manifest because they are in-tree source or IDE metadata (not build caches) are flagged in the snapshot file for the owner's decision.
Verification status (precise): the corrected digest recomputes from the 124 lines of the corrected manifest, and 108 of those 124 entries are byte-identical to the corresponding files of the original uploaded `Rocen.zip`; the other 16 (10 files modified and 6 files added in earlier rounds) cannot be checked without the modified tree. LIMITATION: the working tree that produced the r4.2.1 manifest was no longer present in the sessions that produced r4.2.2 and r4.2.3, so hashes were NOT recomputed over it; the manifest lines are carried forward. This is NOT independent source verification, and no such claim is made without the corresponding source tree. A digest proves only that listed bytes match listed hashes; it does not prove correctness, security or successful execution. The snapshot file keeps the application-source manifest, the excluded-cache inventory and the documentation-package inventory in separate sections whose digests are not mixed.

## Appendix A. Diagrams (ASCII)
### A.1 AAD construction (trusted sources, never the header)
```
 compiled constants ----> context "rocen:note-envelope:v1", magic, format_version, algorithm_id, key_purpose, reserved
 API intent -------------> record_kind (readNote=1 / readManifest=2)
 committed manifest -----> visibility (NOT in the header), note_id (the entry the UI selected), generation, padded_len
 Local Trust Record -----> store_id (and, for the manifest, expected manifest_gen / chain)
        |
        v
 AAD = LP(context)|LP(magic)|LP(fmt)|LP(alg)|LP(purpose)|LP(kind)|LP(vis)|LP(rsv)|LP(store)|LP(note)|LP(gen)|LP(plen)   (128 bytes)
        ^                                                          LP(x) = u32be(len) || x ; key_version NOT included
 file header (claims; no visibility claim) --compare--> must equal the expected values, else refuse BEFORE decrypt; AES-256-GCM(NEK, nonce, AAD) is the final check
```
### A.2 Commit transaction ordering (single writer; see 7.2/7.3)
```
 CHECK (+writer gate) -> RESERVE counter (C += k) -> SEAL+WRITE T1 (same dir) -> FLUSH -> CHECK -> FINALIZE note: link(T1,final) no-replace, dir sync, unlink(T1) -> READBACK note
       -> SEAL+WRITE T2 (manifest m+1, chain) -> FLUSH -> CHECK -> FINALIZE manifest: link(T2,final)  == COMMIT POINT (successful link) ==
       -> READBACK manifest -> UPDATE LTR (last) -> REPORT SAVED -> (deferred) CLEANUP per retention
 crash before COMMIT POINT : manifest m stays committed; new note file / temps are quarantined; counter may overcount by k
 crash after COMMIT POINT  : manifest m+1 verifies (AEAD, expected gen from LTR, chain) -> committed; LTR one behind -> advanced
 LTR ahead of newest manifest: never a crash artifact -> ROLLBACK_SUSPECTED / RECOVERY_REQUIRED
```
### A.3 Private-note authorization sequence
```
 UI            Vault (session library)                 NoteAccess (P2-ACCESS)            Disk
  | open NOTE (no auth) -> list() ------------------------> manifest rows only (opaque PRIVATE NOTE)
  | tap private note
  | reserveNoteId?  (create only) -> random id, session-scoped reservation
  | step-up(id, purpose, password) -------------------------> fresh Password-KEK check; compare unwrapped MK with live key; mint grant(id,purpose)
  | read(id) --> check token+keyGen -> requireGrant(id, read) -> read file (await) -> recheck -> open AEAD (AAD from manifest)
  |             -> recheck -> return NotePlaintext (buffer overwritten and released if the check fails, 13.1) -> screen protection held
  | save(id) --> recheck before each finalization (link); conversions need a NEW verification; lock at any point => abort
```
### A.4 Multi-device / GitHub sequence (6I, proposal S1)
```
 Device A (local vault, store A)        GitHub (untrusted store)            Device B (local vault, store B)
  open note locally (AAD store A)
  re-seal with SYNC context (AAD: listing noteId, recordType, generation; no store_id) --push (CAS fast-forward)-->
                                                                  <--pull listing (path gives noteId/recordType)
                                                       open under B's expectations (first observation if unseen) -> re-seal into store B
 B enrolled by recovery phrase: obtains the same MK (never a second MK), creates its own empty local vault; every remote note is a first observation
 remote lower than local mark -> rollback refused; unknown version -> preserved and surfaced; remote deletion never deletes local data
```
