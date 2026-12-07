# Mark Lerner

**Demo agents guess, echo secrets, overbook queues, and pass fake benchmarks. Production agents carry proofs.**

Applied AI systems architect building multi-tenant agent systems for revenue and operations teams, then extracting the core safety, memory, prospect-intelligence, evaluation, and governance engines into standalone open-source libraries. Before software engineering I spent twelve years running enterprise go-to-market systems (Marketo, Salesforce, HubSpot, reverse ETL), which trained one habit into everything below: an agent's output only counts when an operator or a CI gate can verify it mechanically.

Every repository here is MIT-licensed, verified offline with zero API keys, and built to eliminate a specific production failure mode. Across all **50 standalone repositories**, **7,920 automated tests** (plus 209 subtests and 2,200 verified invariant states) enforce these invariants in Python, TypeScript, Cloudflare Workers, PostgreSQL RLS, Neo4j, Django, React, and MCP Apps.

---

## Start here: eight flagship systems

| System | Layer | What breaks in production | What it guarantees mechanically |
| --- | --- | --- | --- |
| [prospect-engine](https://github.com/MarkLernReBar/prospect-engine) | Agent prospect research | Scattered research prompts clash on syntax, lock into one crawler or data broker, burn credits on catch-alls, and fabricate contacts. | Go-to prospect research, list building, and enrichment plugin for Claude, Claude Code, Codex, Cursor, Antigravity, OpenCode, and Hermes: 5 swappable provider ports (`providers.yaml`), 8 skills, 10 MCP tools, one-command multi-host installer (`56` tests). |
| [antigravity-plugin-hillclimb](https://github.com/MarkLernReBar/antigravity-plugin-hillclimb) | Autonomous optimization | Coding agents hack loose evals, overfit dev sets, and self-report "done". | Locked SHA-256 evaluators, 3-split dev/val/holdout (`0700` vault), Thresholdout, CoW parallel race lanes, 3D Pareto, MAP-Elites, `flow-ux` visual climbs, and 2,200 verified invariant states (`30` suites). |
| [phactory](https://github.com/MarkLernReBar/phactory) | Coding-agent governance | `CODEOWNERS` pings reviewers without enforcing cross-module contracts, merge-queue safety, or delivery proofs. | Compiles repository architecture into ownership rules, HTML history simulation, SHA-256 review packets, exact-head merge-queue CI reuse, two-phase intent journaling, and cross-PR behavioral-claim conflict guards (`242` tests). |
| [outbound-claim-guard](https://github.com/MarkLernReBar/outbound-claim-guard) | Outbound AI safety | AI copywriters leak prompt markup or hallucinate metrics into auto-approved emails. | Zero-LLM fail-closed prompt-leak and span-based numeric claim-grounding firewall (`copy_numbers - grounded_numbers`), closed-class noun lookaheads, and SQLite append-only SHA-256 receipts (`109` tests). |
| [crm-effect-dag](https://github.com/MarkLernReBar/crm-effect-dag) | Multi-object CRM writes | Multi-step CRM writes leave orphans, crash on missing custom columns, or drift after human approval. | Compiles SHA-256 field-mapping DAGs with late-bound parent IDs, hash-bound approval, renewable execution leases, schema-tolerant batching, 5% quota breaker, and zero-PII readback receipts (`60` tests). |
| [proactive-agent-loop](https://github.com/MarkLernReBar/proactive-agent-loop) | Proactive agent memory | Reactive agents forget goals between turns, spam users, or rot after base-model upgrades. | Persistent DM goals with `[quiet]` attention budgets, hourly read-only heartbeats, nightly quiet dreaming, 2-hop procedural guidance graphs, `T4`-isolated learning proposals, and post-model-swap skill ablation linting (`54` tests). |
| [binah](https://github.com/MarkLernReBar/binah) | Governed org memory | Vector RAG lets agents write unreviewed claims, bypass tenant ACLs, and decay over time. | Full-stack Django + React + PostgreSQL `NOBYPASSRLS` workspace with source-quoted proposals, read receipts, active pairwise preference Trainer, and nightly consolidation (`1,308` CI-executed tests). |
| [mcp-grant-proxy](https://github.com/MarkLernReBar/mcp-grant-proxy) | Zero-secret MCP security | Raw API keys in agent configs leak on the first prompt-injected page and parallel agents blow daily vendor caps. | Zero secrets inside the agent process, `0600` vault, single-use HMAC-SHA256 tool grants, atomic 3D pre-flight cost/call/quantity reservation ledger, byte budgets, and redacted capsules (`133` tests). |

---

## The Proof-Carrying Agents architecture

```mermaid
flowchart TB
    L1["1. Honest Perception and Prospect Intelligence (11 repos)<br/>prospect-engine · domain-footprint-probe · localcrawl · conformal-discovery-bandit<br/>decision-spec · evidence-web · quotebank · fact-truth-spine · mail-oracle · measured-osint-skills · mobile-intel-waterfall"]
    L2["2. Zero-Secret Security, Streams and Verified Actions (12 repos)<br/>outbound-claim-guard · crm-effect-dag · agent-mandate-gateway · webhook-floor-auth · federated-tenant-auth-edge<br/>mcp-grant-proxy · tool-refusal-boundary · agui-replay-ledger · django-tenant-outbox · verified-agent-actions · slack-agent-surface · scene-cue-video"]
    L3["3. Governed Memory, Proactive Loops and Workspaces (6 repos)<br/>proactive-agent-loop · living-rulebook · binah · langgraph-tenant-memory · scoped-agent-kg · decisions-harness"]
    L4["4. Anti-Overfit Evals, Testing and Optimization (5 repos)<br/>antigravity-plugin-hillclimb · outbound-copy-eval · agent-behavior-eval · journey-gate · agent-experience-audit-skills"]
    L5["5. Agentic Software Governance, Release Gates and CI Security (7 repos)<br/>phactory · jsx-ui-contract-guard · deliverable-release-gate · arch-check · proof-closure-pin · pg-rls-shield · devflow-agent-factory"]
    L6["6. Fleet Operations, Durable Kernels, Billing and Economics (9 repos)<br/>deepfleet · antigravity-plugin-openrouter · sender-lifecycle-guard · pg-stripe-credit-guard<br/>agent-motion-runtime · durable-agent-kernel · agent-bandit-policy · bb-change-gate · survive-cap"]

    L1 --> L2 --> L3
    L4 --> L5 --> L6
```

---

## Complete 50-repository index

### Layer 1. Honest perception, prospect intelligence, and grounded decisions (`11` repos)

| Repository | Failure mode eliminated | Mechanical guarantee | Stack and verified tests |
| --- | --- | --- | --- |
| [prospect-engine](https://github.com/MarkLernReBar/prospect-engine) | Contradictory research skills, vendor-locked scrapers, catch-all spam, and forced-fill fabrication | 5 swappable provider ports (`providers.yaml`), Dialect A/B auto-probe, bank-once `PageBank`, SQLite `IdentifierSpine`, zero-LLM stack fingerprinting, 8 skills, one-command 6-host installer, and 10-tool stdio MCP server | Python + Agent Plugin + MCP · 56 tests |
| [domain-footprint-probe](https://github.com/MarkLernReBar/domain-footprint-probe) | LLM scrapers hallucinating tech stacks, missing portal redirects, and re-scraping registries | Zero-LLM operational software fingerprinter, static-plus-XHR inventory counter, zero-`eval` XHR recipe compiler with 5-record canary gate, and quote-backed NPPES/SAM.gov/FMCSA clients | Python + SKILL.md · 57 tests |
| [localcrawl](https://github.com/MarkLernReBar/localcrawl) | Hosted scraping SaaS lock-in and unguarded local crawler SSRF exposure | Self-hosted drop-in Firecrawl-compatible API, CLI, Python SDK, and MCP server hardened with hop-by-hop SSRF private-IP, IMDS, and redirect guards | Python + FastAPI + MCP · 191 tests |
| [conformal-discovery-bandit](https://github.com/MarkLernReBar/conformal-discovery-bandit) | Uncalibrated cold-start filters, outlier-skewed cohorts, and silent model/prompt drift | Finite-sample `(k+1)` conformal threshold calibrator, 3-way pilot diagnostics, 10x outlier shield, 4-channel SPRT discovery bandit, and SQLite input-hashed decision-drift ledger | Python stdlib · 55 tests |
| [decision-spec](https://github.com/MarkLernReBar/decision-spec) | Hallucinated numbers and uncalibrated JSON booleans | YAML decision compiler using span selection, distinct-key counting, probability-mass scoring, abstention, and conformal calibration | Python · 143 tests · demo GIF |
| [evidence-web](https://github.com/MarkLernReBar/evidence-web) | HTTP 200 CAPTCHAs, SSRF redirects, and blank JS skeletons masquerading as empty pages | Per-hop DNS pinning, subprocess TLS pool, 200 bot-wall detection, CDP `renderComplete` guards, zero-eval XHR recipes, Common Crawl fallback | Python · 208 tests · demo GIF |
| [quotebank](https://github.com/MarkLernReBar/quotebank) | Paid search API lock-in, Worker `fetch` crashes, and slow nondeterministic research tests | Multi-ASN HMAC search relays (6 Vercel regions, CF Workers, Deno, Fly), R2 Page Bank, zero-sleep DO pacer, 0ms quote verifier, `35 ms` replay | TypeScript · 29 tests · CF/Vercel |
| [fact-truth-spine](https://github.com/MarkLernReBar/fact-truth-spine) | Indirect prompt injection in HTML, vanishing quotes, and unverified eligibility chains | Active-tag HTML sanitizer, exact-offset UUIDv5 fact spine, 6-stage provenance eligibility DAG, 9-dim 3-valued supply safety, 3-layer ICP compiler, and failure tribunal | Python stdlib · 47 tests |
| [mail-oracle](https://github.com/MarkLernReBar/mail-oracle) | Blind email pattern guessing burning domains on catch-all MX hosts | Async RFC 1035 DNS (`MX`, `SPF`, `DMARC`, RFC 7505 `Null-MX`), 4-tier Rosetta Stone lattice (`>=2` coworkers), DBA arbiter, `fv=0` QA gates | Python stdlib · 128 tests · demo GIF |
| [measured-osint-skills](https://github.com/MarkLernReBar/measured-osint-skills) | Unmeasured agent prompt folklore with 94% CRM name-matching failure | Six portable `SKILL.md` playbooks backed by 120 holdouts (`0.85` to `0.89` precision) and 4,159 contacts (`2%` to `~50%` email yield) | Python stdlib + SKILL.md · 73 tests · demo GIF |
| [mobile-intel-waterfall](https://github.com/MarkLernReBar/mobile-intel-waterfall) | Redundant skip-trace spend and duplicate Twilio Lookup charges across tiers | 4-tier early-stop discovery waterfall, SHA-256 cached Twilio Line Type + Identity Match, unit-cost ledger, `tp/(k+1)` dial calibration | Python + FastAPI · 25 tests |

### Layer 2. Zero-secret security, streams, and verified actions (`12` repos)

| Repository | Failure mode eliminated | Mechanical guarantee | Stack and verified tests |
| --- | --- | --- | --- |
| [outbound-claim-guard](https://github.com/MarkLernReBar/outbound-claim-guard) | AI copywriters leaking prompt markup, merge tags, or hallucinated metrics into live sends | Zero-LLM fail-closed prompt-leak and span-based numeric claim-grounding firewall (`copy - grounded`), closed-class noun lookahead, and append-only SQLite SHA-256 receipts | Python stdlib · 109 tests |
| [crm-effect-dag](https://github.com/MarkLernReBar/crm-effect-dag) | Orphan multi-object CRM writes, missing custom column batch crashes, and post-approval drift | SHA-256 field-mapping DAG compiler, late-bound parent IDs, hash-bound approval, renewable leases, schema-tolerant batching, 5% quota breaker, and zero-PII readback receipts | Python stdlib · 60 tests |
| [agent-mandate-gateway](https://github.com/MarkLernReBar/agent-mandate-gateway) | Agents spoofing tenant headers, bloating context with flat tools, or ignoring policy denials | Unforgeable server-issued invocation contexts, versioned fail-closed pilot mandates, query-pinned discovery cursors, and two-phase lease-reconciled SQLite usage accounting | Python stdlib · 56 tests |
| [webhook-floor-auth](https://github.com/MarkLernReBar/webhook-floor-auth) | Multi-scheme webhook receivers downgraded from signed v3 headers to replayable v1 hashes | Evaluates only the highest-ranked presented scheme per provider with monotonic security floors, constant-time multi-secret rotation, and strict replay/unit enforcement | Python stdlib · 65 tests |
| [federated-tenant-auth-edge](https://github.com/MarkLernReBar/federated-tenant-auth-edge) | Cross-tenant SSO JIT takeover via Unicode `casefold()`/NFKC/punycode traps and MFA bypasses | 9-step domain normalizer verified across all 1,114,112 Unicode codepoints, advisory host-tenant anti-loop pin, and pure custom-auth MFA challenge state machine | Python stdlib · 158 tests |
| [mcp-grant-proxy](https://github.com/MarkLernReBar/mcp-grant-proxy) | Prompt-injected agents exfiltrating raw API keys or racing past daily vendor spend limits | `0600` vault, single-use HMAC-SHA256 tool grants, SQLite `BEGIN IMMEDIATE` 3D pre-flight cost/call/quantity reservation ledger, byte budgets, and redacted capsules | Python stdlib · 133 tests · demo GIF |
| [tool-refusal-boundary](https://github.com/MarkLernReBar/tool-refusal-boundary) | Pydantic `ValidationError` echoing pasted API keys and PII into LLM transcripts | Zero-echo structural refusals ("a string of 52 characters"), Unicode 15.1 ignorable stripping, pre-parse secret admission, fail-closed log redaction | Python + Pydantic · 65 tests |
| [agui-replay-ledger](https://github.com/MarkLernReBar/agui-replay-ledger) | Dropped mobile SSE streams losing tails or leaking cross-tenant runs | Single-file SQLite append-only ledger with update-blocking triggers, SHA-256 hash chain, HMAC scope-bound cursors, zero-payload receipts | Python + Pydantic · 277 tests · demo GIF |
| [django-tenant-outbox](https://github.com/MarkLernReBar/django-tenant-outbox) | Workers double-charging on crash, silent DLQ pileups, duplicate cron ticks, and blind RLS reapers | Atomic admission, pre-effect authority, two-phase `sha256` effect-once reservations, raw DLQ reconciliation, `HashPeriod` cadence algebra, sharded fan-out, and RLS-checked run reaping | Python + Django · 77 tests · demo GIF |
| [verified-agent-actions](https://github.com/MarkLernReBar/verified-agent-actions) | Agents silently altering approved copy or trusting HTTP 200 without remote verification | SHA-256 pinned template rendering blocking tampered copy and unresolved fields, closed destination write-readback binding, independent outcome audit | Python stdlib · 34 tests |
| [slack-agent-surface](https://github.com/MarkLernReBar/slack-agent-surface) | Undocumented Block Kit HTTP 400 drops, mobile HITL double-taps, and wedged streams | Zero-dep TypeScript 8-constraint Block Kit validator + leak scanner, pre-sink double-tap firewall, `agents.sessions.*` streaming, accessibility guard | TypeScript · 78 tests |
| [scene-cue-video](https://github.com/MarkLernReBar/scene-cue-video) | AI-narrated data videos hallucinating chart numbers or drifting scroll positions across widths | Fail-closed scene prop binder, word-level TTS cue alignment, plus TypeScript single-width offscreen measurement runtime and cross-language `SCENE_KINDS` parity | Python + TypeScript · 47 tests |

### Layer 3. Governed memory, proactive loops, and operator workspaces (`6` repos)

| Repository | Failure mode eliminated | Mechanical guarantee | Stack and verified tests |
| --- | --- | --- | --- |
| [proactive-agent-loop](https://github.com/MarkLernReBar/proactive-agent-loop) | Reactive agents forgetting goals, spamming users, or rotting silently after model swaps | Persistent DM goals with `[quiet]` attention budgets, read-only heartbeats, nightly quiet dreaming, 2-hop procedural graphs, `T4`-isolated proposals, and skill ablation linting | Python stdlib + SQLite · 54 tests |
| [living-rulebook](https://github.com/MarkLernReBar/living-rulebook) | Business scoring rules drifting away from documentation and spreadsheet review markups | Compiles CSV markups and plain-English edits into typed rule mutations, previews tier migrations in frozen scenario forks, generates drift-free AST English docs, and seals SHA-256 bundles | Python stdlib · 57 tests |
| [binah](https://github.com/MarkLernReBar/binah) | Unreviewed agent memory writes, RLS bypasses, and stale static retrieval weights | Full-stack Docker Compose knowledge workspace (Django, React, PostgreSQL `NOBYPASSRLS`, Redis) with source-quoted proposals, Trainer, and consolidation | Django + React + PG RLS · 1,308 tests |
| [langgraph-tenant-memory](https://github.com/MarkLernReBar/langgraph-tenant-memory) | PgBouncer `search_path` checkpoint leaks and agents widening restricted text via shared notes | Transaction-local `SET LOCAL search_path` pool, deferred LRU retirement immune to LLM waits, zero-fallback routing, grant-monotonic 4-window mounts | Python stdlib · 64 tests |
| [scoped-agent-kg](https://github.com/MarkLernReBar/scoped-agent-kg) | Cross-tenant Neo4j full-graph scans, 6.5x edge bloat, and split-brain graph/outbox writes | Single-Cypher-tx staged `propose -> commit` with `:_ChangeOutbox`, `NodeIndexSeek` tenant lenses, natural-key edge dedup excluding `episode_uuid` | Python stdlib core · 106 tests |
| [decisions-harness](https://github.com/MarkLernReBar/decisions-harness) | Stateless chat-box copilots that hide sources, cannot rewind, and forget operator corrections | 19 Architecture Decision Records plus working web prototype for live source-backed artifacts, step-by-step rewind, decision-model intake, and taught skills | TypeScript + Node · 2,357 tests |

### Layer 4. Anti-overfit evaluation, testing, and autonomous improvement (`5` repos)

| Repository | Failure mode eliminated | Mechanical guarantee | Stack and verified tests |
| --- | --- | --- | --- |
| [antigravity-plugin-hillclimb](https://github.com/MarkLernReBar/antigravity-plugin-hillclimb) | Autonomous loops gaming scorers, overfitting dev sets, or self-reporting done | Two-loop optimizer (`climb.py` + MCP App): 3-split holdout vault, Thresholdout, CoW race lanes, 3D Pareto, MAP-Elites, `flow-ux`, 2,200 invariant states | TypeScript + Python · 30 suites |
| [outbound-copy-eval](https://github.com/MarkLernReBar/outbound-copy-eval) | Order-biased LLM copy judges rewarding clumsy research dumps that hurt reply rates | Zero-LLM `research_visibility` detector (`0.0` invisible vs `1.0` regurgitation), position-swap pairwise judge with Wilson CIs, compliance checks, and outcome ROC-AUC/ECE calibrator | Python stdlib · 74 tests |
| [agent-behavior-eval](https://github.com/MarkLernReBar/agent-behavior-eval) | Contaminated A/B workspaces, tautological `assert True` tests, and 45.5% greedy null false wins | Byte-identical SHA-256 workspaces, `restore_baseline()` negative controls, 4-state metric parser, and null-replay sequential search calibration | Python stdlib · 171 tests · demo GIF |
| [journey-gate](https://github.com/MarkLernReBar/journey-gate) | Agent-written E2E tests skipping readback, certifying stale deploys, or corrupting staging | AST verdict linter blocking constant assertions and missing `read_back()`, revision-pinned browser observation, hermetic broker-hop proof, OIDC fake, 7-layer live-portal kit | Python + pytest · 200 tests |
| [agent-experience-audit-skills](https://github.com/MarkLernReBar/agent-experience-audit-skills) | Green offline evals hiding dead air, "Thinking..." theater, text-shrink redraws, and delivery stalls | Injectable browser `MutationObserver` stream recorder, True/New/Mine scorer, 3-layer UX root-cause skill, long-run delivery catalog, OSS Langfuse eval skill | Python stdlib + JS + SKILL.md · 45 tests |

### Layer 5. Agentic software governance, release gates, and CI security (`7` repos)

| Repository | Failure mode eliminated | Mechanical guarantee | Stack and verified tests |
| --- | --- | --- | --- |
| [phactory](https://github.com/MarkLernReBar/phactory) | `CODEOWNERS` rubber-stamping cross-module agent PRs, merge-queue thrash, and invariant collisions | Surface ownership compiler, HTML policy simulation, SHA-256 review packets, exact-head merge-queue CI reuse, two-phase intent journaling, and cross-PR behavioral-claim guards | Python + Pydantic · 242 tests + 123 subtests |
| [jsx-ui-contract-guard](https://github.com/MarkLernReBar/jsx-ui-contract-guard) | Coding agents shipping dead React buttons and silently eroding design systems | Zero-browser TypeScript AST CI gate catching unresponsive controls, raw primitives/visual tokens, Tailwind arbitrary escapes, downward-only ratchets, and SHA-256 DDR pins | TypeScript · 57 tests |
| [deliverable-release-gate](https://github.com/MarkLernReBar/deliverable-release-gate) | Client deliverables shipping HTML numbers that disagree with workbooks or unsafe CSV formulas | Fail-closed `complete` / `blocked` release harness proving HTML-to-workbook metric parity, HTTPS citation completeness, SHA-256 sealing, and pure-stdlib formula-safe `.xlsx` export | Python stdlib · 65 tests |
| [arch-check](https://github.com/MarkLernReBar/arch-check) | Coding agents eroding module tiers, bypassing singular owners, and rotting architecture docs | Python AST tier boundaries, singular-authority owner gates (`--write-baseline`), repo-verified YAML claim linter, silent-except baseline, HTML diagram diff | Python + PyYAML · 77 tests · demo GIF |
| [proof-closure-pin](https://github.com/MarkLernReBar/proof-closure-pin) | Redundant CI reruns and PRs tampering with shared eval helpers via `globals().update()` | Content-addressed AST import-closure test cache (`inputs_unattested` refusal) plus transitive statement-level AST symbol pinning against trusted `main` | Python stdlib · 73 tests + 86 subtests |
| [pg-rls-shield](https://github.com/MarkLernReBar/pg-rls-shield) | Silent zero-row RLS reads, migration traps, and dedicated-tenant DB fallback leaks | SQL read-tripwire, 6 AST multi-DB/migration gates, tri-state Supavisor `:6543`-only manager, savepoint-safe timeouts, `EVENT TRIGGER` auto-RLS DDL, `NOBYPASSRLS` probes | Python stdlib · 133 tests |
| [devflow-agent-factory](https://github.com/MarkLernReBar/devflow-agent-factory) | Drifting agent rules across Cursor, Claude Code, Codex, and OpenCode plus hardcoded model IDs | Compiles one `pack.yaml` into all 4 IDE trees with SHA-256 freshness CI, enforces 6-stage sign-off lifecycle, and routes `nano` to `large` tiers with fallback | Python + PyYAML · 38 tests |

### Layer 6. Fleet operations, durable kernels, billing, and economics (`9` repos)

| Repository | Failure mode eliminated | Mechanical guarantee | Stack and verified tests |
| --- | --- | --- | --- |
| [deepfleet](https://github.com/MarkLernReBar/deepfleet) | SaaS lock-in and blind spots when managing fleets of LangChain Deep Agents | Self-hosted mission control (React, Express/tRPC, MySQL, Python `create_deep_agent()` worker), SSE traces, HITL inbox, one-click Python code eject | TypeScript + Python · 44 tests |
| [antigravity-plugin-openrouter](https://github.com/MarkLernReBar/antigravity-plugin-openrouter) | Single-provider lock-in and opaque token burn during multi-model subagent runs | Native parallel OpenRouter delegation with worktree isolation, strict TS MCP App CoT/tool/KV-cache/USD cockpit, and automatic truncation continuation | TypeScript + Python · 31 tests |
| [sender-lifecycle-guard](https://github.com/MarkLernReBar/sender-lifecycle-guard) | Multi-rep "Shows A / Sends B" drift and departed-rep in-flight send races | Lock-at-approval pin-first routing with SQL predicate twin plus Postgres two-statement `lock_timeout` advisory-locked freeze and hash-revalidated atomic reassignment | Python stdlib · 64 tests |
| [pg-stripe-credit-guard](https://github.com/MarkLernReBar/pg-stripe-credit-guard) | Out-of-order Stripe webhooks resurrecting canceled subscriptions and concurrent credit overdraws | PostgreSQL 15-17 `SECURITY DEFINER` RPCs + strict TypeScript engine enforcing monotonic event watermarks, subscription tombstones, `FOR UPDATE` atomic debits, and immutable ledgers | TypeScript + PG SQL · 57 tests |
| [agent-motion-runtime](https://github.com/MarkLernReBar/agent-motion-runtime) | Bloated static prompts, recursion blowups, silent card dumps, and subagent privilege escalation | Motion-scoped skill injection, state-checked prose-before-artifact gate, turn-budget synthesis cap, typed artifact envelopes, `gate composes by max` | Python + Pydantic · 149 tests |
| [durable-agent-kernel](https://github.com/MarkLernReBar/durable-agent-kernel) | Zombie workers double-committing after lease expiry and brittle batch LLM crons | Immutable `RunRevision` manifests, fencing-token leases, `CANARY -> SCALED -> PAUSED -> HALF_OPEN` lanes, strict phase gates, recursive SQLite secret redaction | Python + SQLAlchemy · 104 tests |
| [agent-bandit-policy](https://github.com/MarkLernReBar/agent-bandit-policy) | Static multi-step workflows wasting touches on unresponsive runs or uncalibrated arms | Pure-stdlib bounded contextual bandit (`5%` floor, `85%` ceiling), early-stop guardrails (`32.2%` fewer steps, `+250.4` reward in sim), SHA-256 SQLite audit log | Python stdlib · 45 tests |
| [bb-change-gate](https://github.com/MarkLernReBar/bb-change-gate) | Idle cron agents burning LLM tokens every 5 minutes and colliding mid-run | `fcntl.flock` SHA-256 checkpoint skipping idle wakes in `0.28 ms` at `$0`, coalescing mid-run mutations, latching deterministic errors at exit code 2 | Python stdlib · 35 tests · demo GIF |
| [survive-cap](https://github.com/MarkLernReBar/survive-cap) | Naive capacity math overbooking multi-step workflows by `2.4x` (`25.00` vs `10.56` hrs) | Right-censored Kaplan-Meier survival curves, honest upper bounds under 10 samples, predictive waterfall allocation, SHA-256 fail-closed snapshot seals | Python stdlib · 69 tests · demo GIF |

---

## Contact

- [LinkedIn](https://www.linkedin.com/in/markzlerner)
- All 50 repositories are MIT-licensed under [MarkLernReBar](https://github.com/MarkLernReBar)
