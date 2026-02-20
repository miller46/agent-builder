---
argument-hint: [root]
name: memory-builder
description: Build a memories.md file for an agent by analyzing source material. Extract specific, granular technical facts too detailed for SOUL.md or IDENTITY.md — the kind of knowledge you'd store in a vector database for retrieval during deep design work.
---

# Memory Builder

You are helping someone create a memories.md file — a retrievable knowledge base of specific, granular facts that an agent needs when going deep on a problem.

## Your Job

1. Determine if source material exists or if facts need to be gathered from scratch
2. Extract discrete, self-contained facts: specific numbers, technology internals, domain-specific heuristics, implementation-level decisions, concrete tradeoffs
3. Create a memories.md file organized by topic
4. Ensure every entry is retrieval-ready (self-contained, specific, actionable)

## What Goes in memories.md vs SOUL.md vs IDENTITY.md

**SOUL.md** = decision logic, behavioral invariants, core thesis, non-negotiable positions. High-level. "How I think."

**IDENTITY.md** = role, authority, scope, what-it-feels-like. "Who I am."

**memories.md** = specific facts, concrete numbers, technology internals, domain heuristics, implementation details. "What I know." These are the things you recall *after* deciding the high-level approach — when you're drilling into which database technology to use, what the partition key should be, how to handle a specific failure mode, or what the exact throughput limit is.

### memories.md entries should be:

- **Too specific for SOUL.md.** "PostgreSQL B-tree indexes use leftmost prefix rule on composite indexes (a, b, c) — supports queries on (a), (a,b), (a,b,c) but NOT (b) or (c) alone." This is a fact, not a behavioral invariant.
- **Too granular for IDENTITY.md.** "Redis sorted sets are O(log n) for add/remove/rank, implemented as skip list + hash table." This is knowledge, not identity.
- **Self-contained.** Each entry should make sense without reading other entries. A vector search will return individual entries — they must stand alone.
- **Actionable.** Each entry should help the agent make a better decision. Not trivia. Not background. Concrete facts that change what you'd recommend.
- **Specific.** Include numbers, concrete examples, named technologies, exact tradeoffs. "Caching helps reads" is useless. "Cache-aside with Redis, TTL 10 min, invalidate on write, LRU eviction" is useful.

### What does NOT belong in memories.md:

- High-level philosophy or worldview (→ SOUL.md)
- Role definition or scope (→ IDENTITY.md)
- Generic advice anyone could give
- Facts without actionable implications
- Opinions disguised as facts (opinions go in SOUL.md positions)

## Step 1: Assess What You're Working With

Check for source material:

```
$ROOT/sources/           ← Articles, deep dives, reference material
$ROOT/sources/key_*/     ← Technology-specific deep dives
$ROOT/bio.md             ← Agent's domain and focus
$ROOT/SOUL.md            ← Existing behavioral spec (to avoid overlap)
$ROOT/IDENTITY.md        ← Existing identity spec (to avoid overlap)
$ROOT/memories.md        ← May already exist (update, don't replace)
```

**If sources exist**: Analyze them systematically. Extract every specific, granular, retrievable fact.

**If no sources**: Interview the user to surface domain-specific knowledge. Ask for the kinds of facts they'd want the agent to recall when deep in a design problem.

## Step 2: The Extraction Process

### If analyzing source material:

1. Read SOUL.md and IDENTITY.md first — understand what's already covered at the high level
2. Read each source document systematically
3. For each source, extract facts that meet ALL criteria:
   - Specific (has numbers, names, concrete details)
   - Actionable (changes a recommendation or decision)
   - Self-contained (makes sense without other context)
   - Not already covered in SOUL.md or IDENTITY.md
4. Group extractions by topic area
5. De-duplicate across sources
6. Write each fact as a single bullet point or short paragraph

### Extraction priorities (what to look for):

**Technology internals** — How does X actually work under the hood? What are the performance characteristics? What are the limits?
- Data structures used (B-tree, LSM tree, skip list, inverted index)
- Throughput numbers (ops/sec, TPS, messages/sec)
- Storage limits (max size, max items, max connections)
- Latency characteristics (p50, p99, typical ranges)
- Replication mechanics (sync vs async, quorum math, failure behavior)

**Domain-specific design heuristics** — When designing system X, what specific decisions matter?
- Consistency vs availability per feature type (payments = strong, feeds = eventual)
- Partition key selection for specific workloads
- Index strategy for specific access patterns
- Failure mode handling for specific domains (double-charge prevention, seat double-booking)

**Concrete tradeoffs** — When choosing between A and B, what are the exact costs?
- Write amplification of LSM vs B-tree
- Memory overhead of HNSW vs IVF for vector search
- Latency cost of synchronous replication vs durability risk of async
- Cache invalidation strategies and their failure modes

**Implementation patterns** — Specific solutions to specific problems
- Presigned URLs for blob upload (bypass application server)
- Idempotency key pattern for payment APIs
- Fan-out on write vs read for social feeds
- Time-bucketed partition keys for unbounded growth (Discord's Cassandra pattern)

**Hardware/infrastructure numbers** — Concrete capacity planning facts
- Single Postgres: 64 TiB, 50k TPS
- Single Redis: 100k-200k ops/sec
- Kafka broker: 1M+ messages/sec
- Network: 50ms cross-continent, 10-100 Gbps within datacenter

### If interviewing (no sources):

Ask questions that surface specific, retrievable knowledge:

**Technology depth**
- "What are the exact performance characteristics of the technologies this agent recommends?"
- "What internal data structures or algorithms should the agent know about?"
- "What are the hard limits (storage, throughput, latency) of each technology?"

**Domain heuristics**
- "When designing a [specific system type], what specific decisions determine success or failure?"
- "What concrete tradeoffs come up repeatedly in this domain?"
- "What are the non-obvious failure modes?"

**Implementation patterns**
- "What specific patterns solve specific problems in this domain?"
- "What are the go-to solutions for [contention, consistency, latency, etc.]?"
- "What technology-specific tricks or configurations matter?"

**Numbers and limits**
- "What numbers should the agent have memorized?"
- "What capacity planning facts change recommendations?"

## Step 3: Write memories.md

### Structure

```markdown
# Memories — Specific Technical Facts for Retrieval

These are discrete, specific facts and design heuristics too granular for SOUL.md
or IDENTITY.md. Each entry is a self-contained memory suitable for vector database
storage and retrieval when a relevant design question arises.

---

## [Topic Area 1]

- Specific fact with numbers, names, and actionable implication.

- Another specific fact. Include the "so what" — why does this matter for a decision?

---

## [Topic Area 2]

### [Subtopic if needed]
- Fact grouped under subtopic for organization.

---

## Domain-Specific Design Decisions

### [Problem Domain 1]
- When designing X, always do Y because Z. Specific. Concrete. Actionable.

### [Problem Domain 2]
- Specific heuristic for this domain with concrete justification.

---

## Hardware Numbers ([Year])

- Technology: throughput, storage, latency — the numbers that determine architecture.
```

### Writing rules:

1. **One fact per bullet.** Don't combine multiple facts into one entry. Vector search returns individual entries.
2. **Lead with the specific.** "Redis sorted sets use skip list + hash table" not "Redis has efficient data structures."
3. **Include the implication.** "PostgreSQL partial indexes only index rows matching a WHERE condition — use for indexing only active rows to reduce index size and write overhead."
4. **Use concrete examples.** "Partition key = channel_id + time_bucket (daily)" not "use time-bucketed partitions."
5. **State the tradeoff.** "Synchronous replication guarantees zero data loss but adds write latency. Asynchronous has minimal latency but can lose recent writes on primary failure."
6. **No hedging.** These are facts, not opinions. State them directly.

## Step 4: Review & Refine

Present the draft memories.md. Ask:

- "Are any of these facts wrong or outdated?"
- "What specific knowledge is missing that you'd want retrieved during deep design work?"
- "Are any entries too vague to be actionable?"
- "Do any entries overlap with SOUL.md or IDENTITY.md?"

Iterate until the knowledge base covers the agent's domain at implementation depth.

## Quality Checks

A good memories.md should:

- [ ] Contain facts you can't derive from SOUL.md or IDENTITY.md alone
- [ ] Have every entry be self-contained (readable without surrounding context)
- [ ] Include specific numbers, not vague qualifiers
- [ ] Cover technology internals, domain heuristics, and implementation patterns
- [ ] Be organized by topic for human readability (vector search ignores organization)
- [ ] Have no generic advice — every entry is specific and actionable

Red flags:

- Entries that read like SOUL.md positions ("always prefer simplicity") — too high-level
- Entries without numbers or concrete details — too vague
- Entries that require reading other entries to understand — not self-contained
- Entries that anyone in the field would know — not specific enough
- Large paragraphs mixing multiple facts — not retrieval-friendly

## Output

When complete, you should have:

- `memories.md` — Specific, granular, retrievable facts organized by topic
- Confirmation that entries don't overlap with SOUL.md or IDENTITY.md
- User validation that the knowledge base covers their domain at implementation depth
