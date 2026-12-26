---
title: "Caching for Backend Developers: Patterns, Eviction and Invalidation"
slug: caching-for-backend-developers
date: 2026-12-26
description: "Why scaling your servers still leaves the database as the bottleneck, and how caching takes the load off: cache hits and misses, Redis and its alternatives, read and write patterns, eviction policies and invalidation."
tags: ["Caching", "Redis", "System Design", "Performance", "Backend"]
cover: "https://raw.githubusercontent.com/Vishal287/blog-posts/main/images/caching-for-backend-developers-cover.png"
draft: false
---

When our application grows and more users start using it, we start thinking about scaling it. But does scaling the application actually solve the problem? In some cases, yes. But when we scale our system at the initial level, we face another problem, or at least see a potential issue: a bottleneck, which is the database.

We are scaling the servers that serve and handle the users' traffic, but all of those servers still communicate with our database, which is the single source of truth. We have options to scale the database when we need to, and cloud databases now offer advanced options like auto-scaling. But if we run our own in-house database, it's still a problem.

Later, we can go with database sharding or replication (read or write replicas), but all these techniques require more effort and big changes in the infrastructure. First, we need to understand the requirements. For example, is the traffic that comes into our system read-heavy or write-heavy? What can we implement in our system, with less effort, before going for large changes?

In this post, we look at one solution that makes our system faster and reduces the load on the database during traffic spikes: caching. You'll learn what caching is, why we need it, where it's used, some common caching patterns, eviction policies and invalidation.

## What is caching?

Caching is the process of storing computed results that users request frequently. With it, we respond to users with data quickly, without hitting the actual source (like the database) every time.

In caching, we use two very common terms:

- **Cache hit:** when a user asks for some data, we first check the cache before going to the actual source. If the key matches, it's called a cache hit, and we return that result.
- **Cache miss:** no key in the cache matches the request, so the request goes to the actual server. We call this a cache miss.

There is one formula to measure the cache's effectiveness:

```
Hit ratio = hits / (hits + misses)
```

From a system design point of view, the cache is just a layer between the application and the database. This is only one example; we use caching in other places too.

## Is Redis the only option?

When we talk about caching, one name we hear many times and in many places is Redis. Yes, we use Redis in many places for caching, because it's a fast, in-memory data store, and it provides other options that give us more flexibility and handle some of the rest of the things for us. But is Redis the only option for caching?

No. Redis is one tool we use, but Redis is not the same thing as caching. Caching is the technique; Redis is one tool that makes it easy for us. There are other techniques and processes available for caching:

- **In-process (application) caching:** create a map in our application at the code level, use it for caching and store all the results in it. But there are some problems here. As the cache grows, memory becomes the bottleneck at some point. Also, with code-level caching, when our application scales horizontally, each server has its own copy, and no shared copy exists.
- **Memcached:** an open-source, in-memory key-value caching system. It's similar to Redis, but it has some limitations, and we need to manage some things ourselves:
  - **No persistence:** data lives only in memory, so a restart empties the cache.
  - **No replication:** there is no built-in replication or failover; the client spreads keys across servers.
  - **Strings only:** values are plain strings, with no lists, hashes or sorted sets like Redis.
  - **Limited security:** authentication (SASL) is limited and off by default, so we rely on network isolation.
- **Browser caching:** using HTTP headers, browsers provide caching with some limitations. We mostly use this for front-end use cases, not in all cases. It depends on the use case.

## Common caching patterns (how data gets in and out)

- **Cache-aside (lazy loading):** the app checks the cache. On a miss, it reads the database, writes the result to the cache, and returns it. This is the most common pattern and the default choice.
- **Read-through:** the cache library loads from the database itself on a miss.
- **Write-through:** every write goes to the cache and the database together. The cache stays fresh, but writes get slower.
- **Write-behind (write-back):** write to the cache now and to the database later, asynchronously. Fast, but data is lost if the cache crashes.
- **Write-around:** writes go only to the database, and the cache fills on later reads.
- **Refresh-ahead:** popular keys are refreshed before they expire.

## Is storing data in the cache the complete solution?

No. Storing and accessing data is not a complete solution; we need to manage it too. If we just store data and never clean it, the memory will be full at some point. So we need to delete data from the cache, and we use some techniques for that:

- **LRU (Least Recently Used):** evicts the item that hasn't been accessed for the longest time. This is the most widely used default.
- **LFU (Least Frequently Used):** evicts the item with the lowest total access count. Good when certain items are consistently popular over long periods.
- **FIFO (First In, First Out):** evicts the oldest item added to the cache, regardless of how often it is accessed.
- **TTL (Time To Live):** an expiration mechanism rather than a full-memory eviction rule: each key is given a timer (e.g., 300 seconds) and automatically deleted once it expires.

If we don't set any policy, what happens when the memory is full depends on the tool we use. For example, Redis's default `maxmemory-policy` is `noeviction`: once the `maxmemory` limit is reached, Redis rejects new writes with an OOM (out of memory) error, while reads still work.

## Cache invalidation

When we talk about managing the cache, there is one more concept: invalidation. Invalidation means removing or marking a cached value so the next read goes to the actual source instead of the cache. We use it when we have new data and need to clear the old value, or when the structure of the data changes.

Some common invalidation techniques:

- **TTL-based:** simple, but data is stale until the key expires.
- **Explicit invalidation on write:** update the database, then delete the cache key. Don't update the key in place. Why delete instead of update: two concurrent writes can leave the cache holding the older value.
- **Event-driven invalidation:** MongoDB change streams or a message queue like RabbitMQ or Kafka publish change events, and the cache listens.
- **Versioned keys:** `product:v3:123`. Bump the version and the old keys simply age out.

### A race condition to watch for

Even when you delete the key on every write, one race can still put old data back in the cache:

1. A reader misses the cache and reads the old value from the database.
2. Before the reader writes it to the cache, a writer updates the database and deletes the cache key.
3. The delayed reader now writes the old value into the cache.
4. The cache serves that old value until the key expires.

Fixes: a short TTL as a safety net, delayed double delete (delete the key again a short time after the write), or version checks (write to the cache only if the version is newer).

## Where does caching exist?

- **Client/browser level:** the browser's HTTP cache, controlled by `Cache-Control` headers
- **Network level:** CDN edge servers, like Cloudflare or Amazon CloudFront
- **Application level:** an in-process map or a shared cache like Redis
- **Database level:** the database's own memory cache, like PostgreSQL's shared buffers or MongoDB's WiredTiger cache
- **DNS level:** resolvers and the operating system cache DNS records for their TTL
- **Hardware level:** CPU L1, L2 and L3 caches

## What data should we not cache?

- Data that is updated frequently
- Data that users don't query or request many times
- Large amounts of data
- And so on

We need to make caching decisions based on our requirements and needs.

## Caching is not only for databases

One more thing: caching is not only used to save database operations. We also use it wherever we need to save computation and give a fast response, for example, LLM response caching.

## The takeaway

Before you shard your database or add replicas, check whether your traffic is read-heavy. If it is, a cache in front of the database can take most of the read load with a much smaller change. Start with cache-aside, set a TTL and an eviction policy, and delete the cache key whenever the data changes. Then track your hit ratio to see whether the cache is actually helping.

## What's next

This post covers the basics. In upcoming posts, I'll go into advanced caching topics: what happens when a popular key expires and thousands of requests hit the database at the same time (cache stampede), requests for keys that don't exist (cache penetration), keeping the cache consistent across multiple servers, and scaling Redis itself.

Have questions about caching, or a caching bug you've faced in production? Reach out. I'd love to hear how you're handling it.
