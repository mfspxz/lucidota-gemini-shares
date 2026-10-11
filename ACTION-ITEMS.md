# Action Items — extracted from Zackary's 5 Gemini share sessions (retrieved Oct 10 2026)

Source transcripts: browser-task report in Oct 10 side-chat (full capture for #1, #4; partial ~131k/260-292k chars for #2, #3, #5).
Conversations created May–Jul 2026, published Oct 10 2026. Items marked STALE-CHECK have April–May 2026 dates and need re-verification before acting.

---

## #1 — "Real Estate Fraud Forensics Report" (Rickshaw Robbery / 5490 Ash St) — FULL capture

### Evidence still to obtain (from FORENSICS_REPORT outstanding-items table)
- [ ] AI-1: Download Certificate of Completion for the Addendum from DocuSign portal (envelope ID `C91EC281-4E37-41AD-B5A2-6298A1100386`) — contains April 2024 individual signer timestamps, IP addresses, email delivery confirmation. Owner: Chance.
- [ ] AI-2: Obtain Certificate of Completion for the 10-Day Notice DocuSign envelope (separate envelope, not yet obtained) — confirms who received the notice, when, via what channel. Check email inbox for the March 5 2026 DocuSign notification.
- [ ] AI-3: Recover the lease original PDF — only 4 phone photos exist in evidence. Check whether a signed PDF was emailed in April 2024.

### Case rider (16_LAWYER_READY) — contingency representation inquiry
- [ ] AI-4: Shop the case rider to a contingency lawyer. Defendants: PropertySage + Brocklebank + Hutchinson (Selmak), Nicole Corrado (Oakwyn), 1309910 B.C. Ltd. + Rakhra + Kainth. Exposure estimate $215k (conservative) to $1.5M+ (aggressive). STALE-CHECK: exposure math and "lawyer-ready, 88 items" claim are from ~April 2026.
- [ ] AI-5: Ponyboy $0-rent RTB trap: file naming 1309910 BC Ltd. as respondent to force disclosure of the shell↔PropertySage relationship. STALE-CHECK: April 10 2026 hearing date cited; confirm current status before doing anything.

### Cantrip / FOI campaign (15_PONYBOYS_BIG_DICK_ENERGY)
- [ ] AI-6: Secure WhatsApp export from tenant Ashley Hogan → unlocks contact details for 12+ former tenants in the "Final Days" emergency group. STALE-CHECK.
- [ ] AI-7: 20 FOI requests to 11 government bodies — urgent: BCFSA license files + Fortis BC account transfer records (7-day statutory timeline at time of writing). STALE-CHECK.
- [ ] AI-8: Door-knock 14 former tenants / active PropertySage listings (Tisdall House, Angus House, etc.) for pattern-of-practice evidence. STALE-CHECK.
- [ ] AI-9: File regulatory drafts prepared in-session: WorkSafeBC (asbestos, pre-1990 construction), FINTRAC (numbered-company $4.4M purchase), Technical Safety BC (unpermitted electrical). STALE-CHECK.

### Hunch engine maintenance
- [ ] AI-10: Close the execution gap — 25.29% of hunches (26/91) sit OPEN/unverified. Materially-correct rate on resolved leads is 80% (52/65); directional accuracy 95.38%. The bottleneck is closure capacity, not vision.

---

## #2 — "Orchestration Logic Correction" (resource governor / Krampus Xpress) — PARTIAL capture

### resource_governor.py V2 (ECU architecture — LOCKED decisions from this thread)
- [ ] AI-11: Rewrite `resource_governor.py` as a decoupled concurrency engine: CLOUD_WORKERS (governed by HTTP 429s + API latency only) separate from LOCAL_WRITERS (governed by Postgres pool + memory). Live-read canonical config `05_OUTPUTS/runtime/governor_dials.json` every loop (GLOBAL_MODE AGGRESSIVE/BALANCED/CONSERVATIVE, ceilings, KILL_SWITCH). AIMD scaling: start 20 cloud workers, +5 per clean batch, halve on 429, back off per Retry-After, creep back +2. CLI control surface `resource_governor.py tune`.
- [ ] AI-12: Mandatory 30s synthetic saturation test (`test-saturation`) before main corpus runs; prove 429 handling + throughput logging before production.
- [ ] AI-13: PRODUCTION PROTOCOL — freeze Git bureaucracy during runs: no more git add/commit/checkpointing mid-pipeline; runtime receipts in 05_OUTPUTS are not repo history. Only job: loop the batch launcher and chew the corpus at max AIMD throughput.

### Operational flows (blueprints delivered; implementation open)
- [ ] AI-14: Build FIREHOSE INGEST (async fast-scan → unprocessed queue → Groq parallel extraction → Postgres bulk upsert) on `09_STORAGE/krampuschewing_unpacked/`.
- [ ] AI-15: Build META-SYNTHESIS WEAVER (cross-reference query → Groq graph workers → enriched link DB) for the 121-repo capability graph.
- [ ] AI-16: Build CAPABILITY FACTORY (skill spec → Groq code synthesis → sandboxed execution → success/fail receipt, instant patch cycle on failure).

---

## #3 — "Algorithmic Gauntlet: Compression Theory" — PARTIAL capture

### Codec math verdict (measured, not asserted — implement these before trusting the theory)
- [ ] AI-17: lucicomp v0.2 is DISPROVEN (1.16x on genuine text, not lossless — corruption at byte 1 masked by a length-only check). Do not ship or demo it; it is a broken June artifact.
- [ ] AI-18: Fix §1 CDC coprimality (FALSE — {256, 8192} share factor 2; both Leanstral and Fable caught it). Use genuinely coprime moduli (e.g. 255, 509, 8191).
- [ ] AI-19: Fix §3 CRT addressing — residue tuple is a bijection with position (zero rate savings) and shift-variant on a shift-invariant chunker. Keep CRT only as intra-blob pointer.
- [ ] AI-20: Ablate the §5 ternary mixer (weights clipped to {-1,0,+1}) — the load-bearing risk; may throw away the mixing power that makes PAQ/CMIX win.
- [ ] AI-21: Measure the §9 Fisher-volume term first (NML/MDL geometry term) — cheap, genuinely new, flagged by Fable.
- [ ] AI-22: §2 bijective BWT stands — Leanstral false-positived it (claimed it needs an index; it doesn't). No action.

---

## #4 — "Architectural Blueprint for Intelligent Systems" — FULL capture

### The 9-algorithm arsenal (wiring map delivered)
- [ ] AI-23: `ga_ttt_rotor.py` (Clifford rotor + TTT) → front of the River online learning lane (non-stationary concept drift).
- [ ] AI-24: `kan_hopfield.py` → ALGOS capability router (learned per-dimension similarity for algorithm retrieval).
- [ ] AI-25: `perceptual_rbf_kernel.py` → CHIMNEY ETL dedup stage (near-dedup via perceptual-hash Hamming in RBF exponent).
- [ ] AI-26: `ssim_vfe.py` → confidence-weighted evidence ingestion (SSIM as VFE precision parameter).
- [ ] AI-27: `tropical_map_belief.py` → graph-promotion preflight path scoring (max-plus MAP inference, no exp/log).
- [ ] AI-28: `pathsig_sheaf_restriction.py` → temporal evidence graph coupling updates from evidence-stream path signatures.
- [ ] AI-29: `clifford_voronoi.py` → ontology term clustering where orientation matters (GO-25, Percyphon domain slots).
- [ ] AI-30: `entropic_bayes_damper.py` → evidence_strength scoring (temporal decay + confidence + Shannon entropy, one operator).
- [ ] AI-31: `hoeffding_gini_split.py` → River governor split criterion (formally-grounded Hoeffding bound, r from Gini range).

### Groq sliding-window audit cannon
- [ ] AI-32: Implement `groq_cannon.py` — zero-fucks binary ingester, global char→(file,line) geometry map, sliding windows (12000 chars, 4000 overlap), asyncio semaphore + token-bucket pacing at ≤450k TPM under the 500k cap, adversarial audit prompt, CLEAN-filtered append-only `audit_results.jsonl`.
- [ ] AI-33: Implement Holographic Context pass 1 (the Scout): symbol table injection (minified class/def map), global config injection (500-token env block), "Blood Scent" danger-sink regex pre-pass. Open decision: bolt Symbol Table or Config Injection first.
- [ ] AI-34: "Chokepoint" overlap strategy — nudge chunk boundaries to whole function blocks instead of blind char cuts.
- [ ] AI-35: Terminal post-processor for `audit_results.jsonl` (high-contrast flagged-line printer). Open question from thread.

---

## #5 — "PercyphonAI: Zero-VRAM Entity Generation" — PARTIAL capture

### Locked architecture decisions (do not relitigate)
- [ ] D-1 (LOCKED): Population = 5,000 UUIDs × 129 columns on PostgreSQL, pure 2D coordinate grid (UUID 1–5000 × slot 1–128). The 1/0 hash content is irrelevant — the coordinate is the truth. O(1) lookups. Reaper kills overflow, Aliens breed deficits, procedural hash covers background noise.
- [ ] D-2 (LOCKED): No LLM in the kernel. LLMs are entirely external; the kernel is math + crypto + Postgres + routing.
- [ ] D-3 (LOCKED): xxHash (xxh64/xxh128) replaces SHA-256 for procedural generation (~0.01s vs ~0.8–1.5s for 5k entities); plus ternary-addition modulation of the bit string (bit + {-1,0,+1} → 4-state SIMD execution routing).

### Algorithm stack verdict (from the computer-engineering audit)
- [ ] AI-36: HOT PATH (sub-ms, synchronous): Rete forward chaining → MinHash → Ternary{-1,0,+1} → Bandit router + Bayes update. SHAP and Counterfactuals in the hot path would take latency from 0.01s → 45s; keep them in the SLOW PATH (async workers) with Capybara optimization, Decision Hygiene.
- [ ] AI-37: Dijkstra routing over the ALGOS DAG — composite edge weight = compute time / confidence gain (not raw latency, or Dijkstra always picks the cheapest dumb path). Bellman-Ford if negative weights enter.
- [ ] AI-38: Validators EQ-001 through EQ-100 read and recorded (full list in transcript: namespace bleed, ledger integrity, test floor, anti-slop ratio, false-green bans, moralism refusals, etc.).
- [ ] AI-39: PID watchdog for the Codex session (pure-Python, psutil, gRPC ckdog1 port-50051 health check, <15MB footprint) — final turn's script; verify it exists in the workspace before re-writing.

---

## Meta-notes
- #1 is the legal case; everything else is the machine. #1's dated items (April–May 2026 deadlines) MUST be re-verified against current case state before acting.
- #2/#4 are the "push hardware" lineage — consistent with the Oct standing order for Groq saturation and the asymmetric board-game doctrine.
- #3's verdict (lucicomp v0.2 disproven) should be recorded wherever codec work is referenced; do not let the broken artifact get cited as the theory.
