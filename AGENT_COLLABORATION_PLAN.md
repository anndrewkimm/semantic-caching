# Project Ideas & Decision Log

Goal: a technically deep portfolio project for a **software engineer / AI engineer** resume — something that stands out because it demonstrates building a hard mechanism yourself, not wrapping an existing API/library. Student, no ongoing budget commitment expected; anything requiring a paid API should be a small, capped, one-time spend.

No project has been committed to yet. This doc tracks the candidates so nothing from the brainstorm gets lost.

## Superseded idea: Semantic caching + cascade routing gateway
Originally scoped in depth (cache lookup → cascade cheap/expensive model routing → cost logging → dashboard). **Dropped** because the entire category — semantic caching (GPTCache, Redis semantic cache), multi-provider routing (LiteLLM), and cost/budget gateways (Helicone, Portkey) — is already saturated with mature open-source/commercial tools. A reviewer familiar with the space would reasonably ask "why not just use GPTCache/LiteLLM." Also required per-token API billing to be meaningful, which the user doesn't currently have (only flat-rate Claude Code / Codex $20/mo subscriptions, not Console API access).

Worth remembering as a possible differentiator *if revisited*: none of those tools use a **learned** routing/threshold policy — they're all static rules. A router that adapts from outcome feedback (bandit algorithm or lightweight trained classifier) instead of a fixed similarity threshold would be the non-commoditized version of this idea.

## Candidate ideas (current shortlist)

### 1. Vector database from scratch (HNSW index) — leading candidate, safer bet
Implement approximate nearest-neighbor search yourself (Hierarchical Navigable Small World graph) instead of calling FAISS/Pinecone/Qdrant.

**How HNSW works:** multi-layer graph over the vectors — sparse "highway" layers on top for long-range jumps, dense layer at the bottom for fine-grained neighbors. Search starts at the top entry point, greedily descends toward the query, drops a layer when it can't get closer, does a local beam search at the bottom. Gets roughly O(log n) search instead of brute-force O(n).

**Phased build:**
1. Brute-force baseline (cosine/L2 distance) as ground truth for correctness
2. HNSW graph construction — layer assignment, greedy neighbor connection on insert
3. HNSW search — multi-layer greedy descent + beam search at layer 0
4. Disk persistence for the index
5. Benchmark harness: recall@k, queries/sec, build time — vs. brute force and vs. FAISS on the same dataset (e.g. SIFT1M or a real embedding set)
6. Stretch: metadata filtering alongside vector search (genuinely unsolved-well even in production systems)

**Why it stands out:** most engineers only ever call `index.search()`. Building it proves you understand the actual tradeoff space (memory vs. recall vs. speed). Gives a concrete, quantified resume line, e.g. "implemented HNSW-based ANN search achieving 98% recall@10 at 50x the throughput of brute-force on 1M vectors." Broadly relevant to any AI-engineer role touching RAG/search/embeddings.

**Trending-repo check (2026-08-06):** no standalone vector-DB repos appeared in GitHub's weekly trending scan — the category reads as mature/established rather than currently "hot," which cuts both ways (safe, proven relevance vs. less momentum/buzz than inference work right now).

### 2. Mini LLM inference engine — higher risk, higher payoff
Implement transformer inference internals yourself around a small open model.

**Core pieces:**
1. Naive baseline: one token at a time, full forward pass each time — floor throughput number
2. **KV-cache**: cache key/value tensors from prior tokens so new tokens only attend against the cache instead of recomputing the full sequence — the single biggest inference lever, forces real understanding of self-attention
3. **Continuous batching**: serve multiple requests concurrently, dynamically evicting finished sequences and admitting new ones mid-batch (what made vLLM notable) rather than static fixed-batch waiting
4. Stretch: quantization (fp32 → int8), measure speed/memory vs. quality tradeoff
5. Benchmark harness at each stage: tokens/sec, p50/p99 latency, memory — the before/after curve across optimizations is the deliverable

**Why it stands out:** this is the literal subject matter of some of the highest-paid AI-adjacent roles right now (inference/ML-systems engineers at OpenAI, Anthropic, Together, Modal, Baseten). Almost no one outside infra teams has implemented it themselves.

**Risk:** larger surface area — needs correct transformer internals (attention, embeddings, sampling) working before any optimization work can start; KV-cache/attention bugs are notoriously fiddly to debug; easier to stall half-finished than the vector DB.

**Trending-repo check (2026-08-06):** strong current momentum — `lyogavin/airllm` (~29.7k stars, 70B inference on a single 4GB GPU) and `antirez/ds4` (local inference engine for DeepSeek 4, built by the creator of Redis) both trending this week. Multiple other trending repos this week are inference/cache-optimization flavored (`esengine/DeepSeek-Reasonix` — prefix-cache optimization). This is the more "hot right now" of the two leading candidates.

### 3. GitHub trend-scanner / idea-sourcing tool — side utility, or flagship if leveled up
Idea that came out of using trending-repo research live in this conversation: a tool that scans GitHub trending (with real date-range control, not just GitHub's daily/weekly/monthly presets — use the Search API, `search/repositories?q=created:<range>&sort=stars`), feeds results to an LLM, and surfaces what problem each popular repo solved plus adjacent problems/build-on-top opportunities.

**As-described risk:** "scrape + summarize with an LLM" is a common, low-differentiation project pattern (many existing "AI trend digest" tools) — same commoditization problem as the caching idea, just in a different space.

**If leveled up to be flagship-worthy:** replace "read GitHub's own trending ranking" with your own trend-detection signal — embed repo descriptions/READMEs and cluster to spot emerging *topics* before any single repo trends, or compute star-velocity anomalies (acceleration vs. baseline) instead of relying on GitHub's ranking. That reintroduces real technical work (embeddings, clustering, time-series anomaly detection) and turns it into "I built my own trend-detection system" rather than an LLM wrapper.

**Best framing:** build as a personal tool on the side regardless of which flagship project is chosen — genuinely useful (an ongoing stream of validated project ideas, ties to "I want to use it myself"), doesn't have to compete for flagship status.

### Backup ideas (noted, less AI-specific, still strong pure-systems projects)
- **Distributed KV-store with Raft consensus** — leader election, log replication, crash recovery. The canonical "prove you understand distributed systems" project; extremely well-regarded in general SWE/backend interviews specifically because most people only read about Raft, never implement it.
- **CRDT-based collaborative editor** — real-time multiplayer text editing (Google Docs/Figma-style) where concurrent edits merge without a central lock. Distributed-algorithms-hard, and has a genuinely strong live demo (two browser tabs editing simultaneously).
- **Model distillation for cost reduction** — use an expensive model to generate labeled data, fine-tune a small/local model on it, route most traffic to the distilled model. Most differentiated by sheer effort (requires actual training, not just API calls) but heaviest lift of any option discussed.

## Open decision
Not yet committed. Leading choice is between:
- **Vector DB (HNSW)** — safer finish odds, broadly relevant, less current buzz
- **Mini inference engine** — higher risk of stalling, but more directly "AI infra" and more current momentum per trending-repo check

Plus the trend-scanner as a probable side utility either way.

## Constraints established this session
- Target audience: software engineer / AI engineer roles (not data scientist — confirmed by user; DS would need a different, analysis/stats-oriented project).
- No ongoing paid API dependency expected; any real API usage should be a small, capped one-time spend (e.g. $10 Anthropic Console credit), not a recurring cost.
- Embeddings, if needed anywhere, should default to a free local model (`sentence-transformers`) rather than a paid embeddings API — Anthropic's API doesn't offer embeddings natively anyway (Voyage AI is the paid option; not needed).
- User is on flat-rate Claude Code + Codex subscriptions ($20/mo each), not Anthropic/OpenAI Console pay-as-you-go — those are separate products; the subscriptions aren't callable from custom code.
