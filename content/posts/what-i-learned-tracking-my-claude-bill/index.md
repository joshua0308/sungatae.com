---
title: "What I Learned Tracking My Claude Bill"
date: 2026-12-25T12:00:00-07:00
draft: false
aliases:
  - /posts/reducing-my-claude-bill/
---
Sharing some of my learnings to reduce Claude bill after tracking my usage over the past week.

### 1. Cache write tokens are costing you the most

Continuing a session after cache expires costs you the most because the entire context has to be rewritten to cache, which is the most expensive token type. Depending on whether your cache is warm or not, the same prompt could cost you either 3 cents or 1 dollar. When your cache expires, it's better to clear your context and start fresh if previous conversations aren't critical. What I'm experimenting with is 1h cache ttl with Claude (default is 5m on AWS Bedrock). 1h ttl is 2x the input cost (compared to 1.25x for 5m ttl) but the additional cost is worth it if it saves you from repeated cache writes.

![5m vs. 1h cache TTL](images/cache-ttl.png)

### 2. “/clear” over “/compact”

Compaction is expensive because it rewrites your context and triggers a fresh cache write. If you find yourself compacting often, it could be costing you more than saving you on costs so use it with caution. It's much cheaper to start a new session if you can. I'm experimenting with saving ticket progress on a separate markdown file, which acts as my own `memory.md` outside of Claude so important context is persisted and can be shared across sessions.

![Cache writes after compaction](images/compaction.png)

### 3. Spawning subagents aren't always cheap and could cost you more

Every subagent gets a fresh context and triggers a cache write, which is the most expensive token type. I found this after experimenting in my `claude.md` to delegate tasks to subagents when it can. If you also have this in your `claude.md`, it's worth a revisit. Ask Claude to see if it's actually costing you more by using subagents. Not all tasks are suited for subagents.

![Subagent cache writes and costs](images/subagents.png)
