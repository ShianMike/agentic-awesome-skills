---
name: cache-aside-stale-refill
description: "Fix a cache-aside read that restores a stale value after a write invalidates the key. Reproduce the interleaving and guard cache fills with a generation check."
category: development
risk: critical
source: self
source_type: self
date_added: "2026-12-05"
author: ShianMike
tags: [cache, database, consistency, concurrency]
---

# Prevent Stale Cache-Aside Refills

## Overview

Keep a slow cache miss from repopulating an application-data cache with a value read before a committed update.

## When to Use

- A database row is current but a cache serves its previous value after successful invalidation.
- A write commits and clears a cache key, then a reader that began earlier writes stale data back.
- Shortening a TTL reduces the duration of a repeatable stale-read incident.

## Establish the consistency contract

1. Identify the authoritative store, all writers for the key, and which readers must observe a completed update. Check derived keys as well as direct record keys.
2. Reproduce the ordering. Pause a cache miss after it reads the old committed value. Commit an update and invalidate the key. Resume the miss and check the cache and a new reader against the authoritative store.
3. Record replica lag, delayed invalidation, and stale refills as separate causes. The test for a stale refill must show that the store was already current when the older read wrote the cache.

## Guard the refill

- Commit the write before invalidating the cached value. Advance a generation for the cache key when invalidating. Preserve the generation while an earlier fill can still be running.
- Capture the generation before loading on a miss. Compare it and store the candidate atomically with respect to invalidation. If it changed, discard that candidate, then retry from an appropriate source or bypass the cache for that request.
- Use one shared atomic mechanism for readers and writers across processes. A local mutex works only when every participant uses its state. A read and write issued as independent cache commands leave a race.
- Decide what happens if committing succeeds but invalidation fails. Use a durable change signal or a path that reads the authority for callers that require freshness. TTLs bound retention and provide a fallback. They cannot prevent an old refill from being installed.

## Examples

Run [the paused-miss SQLite fixture](references/verify-stale-refill.md). The write returns after committing and invalidating. The old miss still overwrites an empty cache in the baseline. The generation check forces a fresh load.

## Limitations

- The fixture covers one application process, one key, a shared lock, and reads begun after a successful writer returns. It does not establish linearizability or remove the gap between a database commit and an invalidation.
- Shared caches, independent writers, invalidation delivery failures, replica lag, and stampede prevention require separate tests.

## Safety and side effects

Use disposable data and a cache isolated from live keys. Measure retries and origin load in the deployment that will use the change.

## Sources and related skills

- [Microsoft Azure Cache-Aside pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
- [SQLite connection isolation](https://www.sqlite.org/isolation.html)
- [Redis](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/redis/SKILL.md) shows general cache operations.
- [Backend Architect](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/backend-architect/SKILL.md) discusses selecting a cache architecture.
