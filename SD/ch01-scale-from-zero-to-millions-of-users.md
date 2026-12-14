<div align="center">

# 🏗️ Chapter 1: Scale From Zero to Millions of Users

### *System Design Interview* by Alex Xu · Volume 1

![Source](https://img.shields.io/badge/Book%20pages-PDF%205--33-blue)
![Level](https://img.shields.io/badge/Level-Foundation-green)
![Extras](https://img.shields.io/badge/Extras-gaps%20filled-orange)

[📚 Index](README.md) · [📖 Glossary](../glossary.md) · [Next: Chapter 2 ➡](ch02-back-of-the-envelope-estimation.md)

</div>

---

## 🎯 Why this chapter matters

Every system design answer follows the same story: start with one server, then fix each bottleneck as it appears. This chapter gives you that story and the **vocabulary** for every later chapter (load balancer, cache, CDN, sharding, queue). If you learn only one chapter well, learn this one.

> **How to read these notes**
> 📖 **From the book** = what Alex Xu covers.
> ➕ **Beyond the book** = important points the chapter leaves out. Interviewers often ask about these.
> 🎤 **Interview tip** = how to use the idea in an actual interview.

---

## 📑 Contents

| # | Topic | Book pages (PDF) |
|:-:|---|:-:|
| 1 | [The scaling journey at a glance](#1-the-scaling-journey-at-a-glance) | 5 |
| 2 | [Single server setup](#2-single-server-setup) | 6–7 |
| 3 | [Database: SQL vs NoSQL](#3-database-sql-vs-nosql) | 8 |
| 4 | [Vertical vs horizontal scaling](#4-vertical-vs-horizontal-scaling) | 9 |
| 5 | [Load balancer](#5-load-balancer) | 10–11 |
| 6 | [Database replication](#6-database-replication) | 12–14 |
| 7 | [Cache](#7-cache) | 15–16 |
| 8 | [Content delivery network (CDN)](#8-content-delivery-network-cdn) | 17–19 |
| 9 | [Stateless web tier](#9-stateless-web-tier) | 20–22 |
| 10 | [Data centers](#10-data-centers) | 23–24 |
| 11 | [Message queue](#11-message-queue) | 25 |
| 12 | [Logging, metrics, automation](#12-logging-metrics-automation) | 26–27 |
| 13 | [Database scaling and sharding](#13-database-scaling-and-sharding) | 28–31 |
| 14 | [Millions of users and beyond](#14-millions-of-users-and-beyond) | 32 |
| 15 | [Cheat sheet and interview checklist](#15-cheat-sheet-and-interview-checklist) | |
| 16 | [Practice questions](#16-practice-questions) | |

---

## 1. The scaling journey at a glance

```text
 1 user          Everything on one server
    ↓
 Split web tier and data tier
    ↓
 Add a load balancer + several web servers
    ↓
 Replicate the database (master + slaves)
    ↓
 Add a cache + a CDN
    ↓
 Make the web tier stateless (sessions out of servers)
    ↓
 Add multiple data centers (geoDNS)
    ↓
 Add a message queue (async work)
    ↓
 Add logging, metrics, automation
    ↓
 Shard the database
    ↓
 Millions of users
```

Each step solves **one specific problem**. In an interview, say the problem first, then the fix. Example: *"One web server is a single point of failure, so I add a load balancer."*

---

## 2. Single server setup

### 📖 From the book

At the start, **everything runs on one machine**: web app, database, cache.

### How a request flows

```text
 ┌────────┐  1. api.mysite.com?   ┌─────────┐
 │ Browser│ ────────────────────▶ │   DNS   │
 │ /Mobile│ ◀──────────────────── │ (3rd    │
 └───┬────┘  2. IP 15.125.23.214  │  party) │
     │                            └─────────┘
     │ 3. HTTP request to that IP
     ▼
 ┌────────────────────────┐
 │  Web server (app + DB) │
 └───────────┬────────────┘
             │ 4. HTML page or JSON response
             ▼
        back to the user
```

1. The user types a domain name such as `api.mysite.com`.
2. **DNS** (Domain Name System) turns the name into an **IP address**. DNS is usually a paid service run by someone else, not your server.
3. The browser or app sends an **HTTP request** to that IP.
4. The server returns **HTML** (for web pages) or **JSON** (for apps and APIs).

### Two traffic sources

| Source | What it uses |
|---|---|
| **Web app** | Server-side language (Java, Python, ...) for logic and storage. HTML and JavaScript for the screen. |
| **Mobile app** | HTTP to talk to the server. **JSON** for responses because it is small and simple. |

Example JSON response for `GET /users/12`:

```json
{
  "id": 12,
  "firstName": "John",
  "lastName": "Smith",
  "address": { "street": "621 Pine St", "city": "San Jose" },
  "phoneNumbers": ["408-123-4567", "408-123-9999"]
}
```

### ➕ Beyond the book

**What DNS really does**

| Record | Meaning | Example |
|---|---|---|
| `A` | name → IPv4 address | `api.mysite.com → 15.125.23.214` |
| `AAAA` | name → IPv6 address | |
| `CNAME` | name → another name | `www → mysite.com` |
| `NS` | which servers answer for the domain | |
| `MX` | mail servers | |

- DNS answers are **cached** by browsers, operating systems and ISPs for a time called the **TTL**. That is why DNS changes take time to spread.
- **Round-robin DNS** can return several IPs for one name. It is a very basic way to spread load, but it has no health checks.

**What happens on every request (a bit deeper)**

```text
DNS lookup → TCP handshake → TLS handshake (HTTPS) → HTTP request → response
```

**REST vs other API styles**

| Style | Used for |
|---|---|
| **REST over HTTP + JSON** | Default for web and mobile APIs |
| **gRPC** | Fast service-to-service calls inside the company |
| **GraphQL** | Clients choose exactly which fields they need |
| **WebSocket** | Two-way real-time (chat, live scores) |

**Why one server is risky:** the website, the data and the cache all die together. That is why the next step is splitting tiers.

---

## 3. Database: SQL vs NoSQL

### 📖 From the book

With more users, one machine is not enough. Use **one server for web/mobile traffic (web tier)** and **another for the database (data tier)**. Now each can be **scaled independently**.

```text
 Users ──▶ [ Web server ] ──▶ [ Database server ]
            (web tier)          (data tier)
```

### Relational (SQL) vs non-relational (NoSQL)

| | Relational (SQL) | Non-relational (NoSQL) |
|---|---|---|
| Examples | MySQL, PostgreSQL, Oracle | Cassandra, DynamoDB, HBase, CouchDB, Neo4j |
| Data shape | Tables, rows, columns | Key-value, document, column, graph |
| Joins | Yes, with SQL | Generally **not** supported |
| Age | 40+ years, proven | Newer |

The book's advice: **for most developers, relational is the best default.** Consider NoSQL when:

- you need **super-low latency**
- data is **unstructured** or has no relations
- you only need to **serialize and deserialize** data (JSON, XML, YAML)
- you must store a **massive amount** of data

### The four NoSQL families

| Family | Idea | Good for | Examples |
|---|---|---|---|
| **Key-value** | `key → value`, like a giant dictionary | Sessions, caches, carts | Redis, DynamoDB, Riak |
| **Document** | JSON-like documents, flexible fields | Catalogs, user profiles, CMS | MongoDB, CouchDB |
| **Column-family** | Rows with many sparse columns, grouped by key | Time series, logs, huge write volume | Cassandra, HBase |
| **Graph** | Nodes and edges | Social networks, recommendations, fraud | Neo4j |

### ➕ Beyond the book

**ACID (what SQL databases promise)**

| Letter | Meaning | Plain words |
|---|---|---|
| **A** Atomicity | All or nothing | A bank transfer either moves money out **and** in, or does nothing |
| **C** Consistency | Rules always hold | Balance never goes negative if forbidden |
| **I** Isolation | Parallel transactions do not disturb each other | Two people buying the last ticket |
| **D** Durability | Committed data survives a crash | Power cut after commit does not lose it |

**BASE (what many NoSQL systems offer instead):** *Basically Available, Soft state, Eventually consistent.*

**CAP theorem:** when the network splits (a **P**artition), a distributed store must choose between **C**onsistency and **A**vailability.

| Choice | Behaviour during a partition | Example |
|---|---|---|
| **CP** | Refuses some requests to stay correct | Banking, HBase |
| **AP** | Answers always, data may be stale for a while | Cassandra, DynamoDB (default) |

**How to choose in an interview**

```text
Need transactions, joins, strong consistency?        → SQL
Huge scale, simple access by key, flexible schema?    → NoSQL
Not sure?                                             → Start with SQL, say why,
                                                        and name when you would add NoSQL.
```

🎤 **Interview tip:** never say "NoSQL is faster" without a reason. Say what access pattern makes it a good fit.

**Other things to know**

- **Indexes** make reads fast and writes a little slower. A missing index is the most common cause of a slow query.
- **Connection pooling** matters: opening a database connection is expensive, so apps reuse a small pool.
- You can use **both** in one system (polyglot persistence): SQL for orders, Redis for sessions, a search engine for text search.

---

## 4. Vertical vs horizontal scaling

### 📖 From the book

| | **Vertical** (scale up) | **Horizontal** (scale out) |
|---|---|---|
| What | Bigger machine (more CPU, RAM) | **More machines** |
| Simple? | ✅ Very simple | ❌ More moving parts |
| Limit | ❌ Hard hardware limit | ✅ Practically unlimited |
| Failover | ❌ None. One machine down = all down | ✅ Others keep working |
| Cost | ❌ Big machines cost disproportionately more | ✅ Many cheap machines |

```text
 Vertical:   [ small ] ──▶ [  BIGGER  ] ──▶ [   HUGE   ]

 Horizontal: [ s ] ──▶ [ s ][ s ] ──▶ [ s ][ s ][ s ][ s ]
```

Use vertical when traffic is low. Use horizontal for large scale.

### ➕ Beyond the book

- Vertical scaling often needs **downtime** to resize a machine.
- Horizontal scaling forces new questions: how to **split traffic** (load balancer), **share state** (stateless tier), **keep data consistent** (replication, sharding).
- A good rule: **start vertical, design for horizontal.** Stack Overflow ran on very few big databases for years, so do not shard before you must.
- The best answer is usually a mix: scale **up** databases (hard to split), scale **out** stateless web servers (easy to split).

---

## 5. Load balancer

### 📖 From the book

A **load balancer (LB)** spreads incoming traffic across several web servers.

```text
                         ┌──▶ Web server 1 (10.0.0.1)
 Users ──▶ [ Load ] ─────┤
          Balancer       └──▶ Web server 2 (10.0.0.2)
         (public IP)           private IPs only
```

Key points:

- Users connect to the **public IP of the load balancer**, never directly to web servers.
- Servers talk over **private IPs** (reachable only inside the network). That is also **better security**.
- If **server 1 goes offline**, all traffic goes to server 2. The site stays up.
- If traffic grows, **add more servers** to the pool. The LB starts using them automatically.

This fixes **"no failover"** and improves **availability** of the web tier.

### ➕ Beyond the book

**1. Load balancing algorithms**

| Algorithm | How it picks a server | Best for |
|---|---|---|
| **Round robin** | 1, 2, 3, 1, 2, 3 ... | Equal servers, similar requests |
| **Weighted round robin** | Stronger servers get more | Mixed server sizes |
| **Least connections** | Server with fewest active connections | Long-lived or uneven requests |
| **Least response time** | Fastest server wins | Latency-sensitive apps |
| **IP hash** | `hash(client IP) → server` | Same client sticks to same server |
| **Consistent hashing** | Key maps to a ring of servers | Caches, sharded services (Chapter 5) |

**2. Layer 4 vs Layer 7**

| | **L4** (transport) | **L7** (application) |
|---|---|---|
| Looks at | IP and port (TCP/UDP) | HTTP path, headers, cookies |
| Speed | Faster, simpler | Slower, smarter |
| Can do | Forward connections | Route `/api` vs `/images`, terminate TLS, rewrite, A/B test |
| Example | AWS NLB | AWS ALB, Nginx, HAProxy |

**3. Health checks.** The LB pings each server (for example `GET /health` every 5 seconds). If a server fails several checks it is taken out of rotation. It returns when healthy again.

**4. The LB itself is a single point of failure.** Fix: run **two or more load balancers** (active-passive or active-active) sharing a virtual IP, or use a managed cloud LB that does this for you.

**5. Other jobs a load balancer does**

- **TLS termination:** decrypts HTTPS once, so web servers do not need to.
- **Connection draining:** finishes in-flight requests before removing a server.
- **Rate limiting and DDoS protection** (see Chapter 4).
- **Sticky sessions** (discussed in section 9; avoid if you can).

🎤 **Interview tip:** after drawing a load balancer, say *"and the LB is redundant too"* so you do not leave a hidden SPOF.

---

## 6. Database replication

### 📖 From the book

**Replication** keeps **copies** of data on several database servers.

- **Master (primary):** handles **writes** (insert, update, delete).
- **Slaves (replicas / secondaries):** get copies from the master and handle **reads** only.
- Most apps read much more than they write, so there are **more slaves than masters**.

```text
              writes
 Web servers ────────▶ [ MASTER ] ───copy───┐
      │                                     ▼
      │      reads                    [ SLAVE 1 ]
      └──────────────────────────────▶[ SLAVE 2 ]
                                      [ SLAVE 3 ]
```

### Three benefits

| Benefit | Why |
|---|---|
| ⚡ **Better performance** | Reads are spread across many slaves, so more queries run in parallel |
| 🛡️ **Reliability** | If a data center is destroyed, copies elsewhere survive |
| 🟢 **High availability** | The site keeps working if one database goes offline |

### What happens when a database goes down

| What failed | What the system does |
|---|---|
| **The only slave** | Reads go to the master for a while. A new slave replaces it. |
| **One of many slaves** | Reads go to the other healthy slaves. A new one replaces it. |
| **The master** | A slave is **promoted** to master. A new slave is added. |

The book warns that promotion is **not that simple**: the chosen slave may be **behind**, so you may need **data recovery scripts**. Multi-master and circular replication exist but are more complex.

### The flow in the full design

1. User gets the load balancer's IP from DNS.
2. User connects to the load balancer.
3. Request goes to server 1 or server 2.
4. Server **reads** from a slave.
5. Server sends all **writes** to the master.

### ➕ Beyond the book

**Synchronous vs asynchronous replication**

| | **Synchronous** | **Asynchronous** |
|---|---|---|
| Master waits for replica? | Yes | No |
| Write latency | Higher | Lower |
| Data loss if master dies | None | Possible (last few writes) |
| Replica always up to date? | Yes | No, it **lags** |
| Typical use | Critical data, 1 sync replica | Default for scale |

A common compromise is **semi-synchronous**: wait for **one** replica, not all.

**Replication lag and its bug.** With async replication, a user can write, then read from a slave that has not received the write yet:

```text
 t0  User updates profile name  → master          ✔
 t1  User reloads page           → slave (stale)   ✘ shows OLD name
```

Fixes:

- **Read-your-writes:** for a short time after a user writes, read from the master.
- **Sticky reads:** send a user's reads to the same replica.
- Read from the master for critical reads (balance, checkout).

**Failover details**

- **Detection:** monitors use heartbeats. Too aggressive and you get false failovers.
- **Split brain:** two nodes both think they are master. Prevent with a **quorum** vote or a **fencing** mechanism.
- Tools: MySQL Group Replication, Patroni (Postgres), AWS RDS Multi-AZ, Orchestrator.

**Other replication shapes**

| Type | Idea | Trade-off |
|---|---|---|
| Single-leader (book's model) | One master | Simple. Writes limited to one node. |
| Multi-leader | Several masters, often one per region | Write conflicts must be resolved |
| Leaderless | Any node takes writes; quorum reads/writes (Cassandra, DynamoDB) | Tunable consistency |

> ⚠️ **Replication is not a backup.** A bad `DELETE` replicates to all copies. Keep separate backups and test restores.

**Terms:** newer docs say **primary/replica** instead of master/slave. Know both.

---

## 7. Cache

### 📖 From the book

A **cache** is fast **temporary storage** (memory) for results that are **expensive to compute** or **read often**. Without it, every page load hits the database again and again.

```text
 Web server ──1──▶ [ Cache ] ── hit ──▶ return data
      │                │
      │              miss
      │                ▼
      └──2──▶ [ Database ] ──3──▶ save result in cache ──▶ return data
```

This pattern is called a **read-through cache** in the book. (More precisely, when the **application** itself fills the cache on a miss, as drawn above, it is usually called **cache-aside**. See the next table.)

Typical cache code (pseudo-code, Memcached style):

```python
def get_user(user_id):
    key = f"user:{user_id}"
    data = cache.get(key)
    if data is not None:           # cache hit
        return data
    data = db.query_user(user_id)  # cache miss: go to the database
    cache.set(key, data, ttl=300)  # save for 5 minutes
    return data
```

### Benefits of a separate cache tier

- Better performance
- Less load on the database
- Can be **scaled independently**

### Five considerations from the book

| # | Consideration | Advice |
|:-:|---|---|
| 1 | **When to cache** | Data that is **read often, changed rarely**. Memory is volatile, so never keep your only copy in cache. |
| 2 | **Expiration policy** | Set a TTL. Not too short (constant reloads). Not too long (stale data). |
| 3 | **Consistency** | Database and cache can differ because updating both is not one transaction. Hard across regions. |
| 4 | **Mitigating failures** | One cache server is a **SPOF**. Use several, in different data centers. **Over-provision memory** by some percentage. |
| 5 | **Eviction policy** | When full, remove something. **LRU** (least recently used) is most popular. Also **LFU**, **FIFO**. |

**SPOF** = single point of failure: a part that stops the whole system if it fails.

### ➕ Beyond the book

**1. Caching strategies (the book only names read-through)**

| Strategy | Read path | Write path | Pros | Cons |
|---|---|---|---|---|
| **Cache-aside (lazy loading)** | App checks cache, on miss loads from DB and fills cache | App writes DB, then **deletes** cache entry | Simple. Only needed data cached. | First request slow. Brief stale window. |
| **Read-through** | Cache itself loads from DB on a miss | n/a | App code simpler | Needs a smart cache layer |
| **Write-through** | | Write cache **and** DB together | Cache always fresh | Slower writes. Caches data never read. |
| **Write-back (write-behind)** | | Write to cache, DB updated **later** | Very fast writes | Data loss if cache dies before flush |
| **Write-around** | | Write to DB only, skip cache | Avoids filling cache with one-off data | First read after write misses |

Most systems use **cache-aside with delete-on-write**. Say this in interviews.

**2. Eviction policies in plain words**

| Policy | Evicts | Good when |
|---|---|---|
| **LRU** | Item not used for the longest time | General purpose |
| **LFU** | Item used the fewest times | Stable popular items |
| **FIFO** | Oldest inserted | Simple, rarely best |
| **TTL** | Expired items | Time-limited data |
| **Random** | Random item | Cheap and surprisingly decent |

**3. Three classic cache problems**

| Problem | What happens | Fix |
|---|---|---|
| **Cache stampede** (thundering herd) | A hot key expires and **thousands** of requests hit the DB at once | Lock so only one request rebuilds the value. Add small random jitter to TTLs. Refresh hot keys before they expire. |
| **Cache penetration** | Requests for keys that **do not exist** always miss and hit the DB (attack or bug) | Cache "not found" with a short TTL. Use a **Bloom filter** to reject impossible keys. Validate input. |
| **Cache avalanche** | Many keys expire at the **same time**, or the cache dies, DB is flooded | Randomize TTLs. Use replicated cache clusters. Add rate limiting and circuit breakers. |

**4. Where caches live**

```text
Browser cache → CDN → Load balancer / reverse proxy → App in-memory cache → Distributed cache (Redis) → DB buffer pool
```

**5. Memcached vs Redis**

| | Memcached | Redis |
|---|---|---|
| Data types | Strings only | Strings, lists, sets, sorted sets, hashes, streams |
| Persistence | No | Optional (snapshots, append log) |
| Replication | No (client-side) | Yes, plus clustering |
| Use | Simple, fast object cache | Cache, sessions, leaderboards, rate limits, pub/sub |

**6. Useful numbers.** A good cache hit rate is above about **90%** for read-heavy systems. If it is low, you are caching the wrong things or the TTL is too short.

**7. Invalidation is hard.** Famous saying: *"There are only two hard things in computer science: cache invalidation and naming things."* Prefer short TTLs plus delete-on-write over trying to be perfectly in sync.

---

## 8. Content delivery network (CDN)

### 📖 From the book

A **CDN** is a network of servers spread around the world that stores **static content** (images, videos, CSS, JavaScript). Users get files from the **closest** CDN server, so pages load faster.

```text
  User in Los Angeles ──▶ CDN edge (San Francisco)  ⚡ fast
  User in Europe      ──▶ CDN edge (Frankfurt)      ⚡ fast (if present)
                              │ miss
                              ▼
                      Origin (web server or S3)
```

### How it works (6 steps)

1. User A requests `https://mysite.cloudfront.net/logo.jpg`. The domain belongs to the CDN provider.
2. If the CDN does **not** have it, it asks the **origin** (web server or storage like Amazon S3).
3. The origin returns the file with an optional **TTL** header (how long to cache).
4. The CDN **caches** it and returns it to User A.
5. User B asks for the same file.
6. The CDN returns it from cache until the TTL ends.

### Four considerations from the book

| Topic | Advice |
|---|---|
| 💰 **Cost** | You pay for data in and out. Rarely used files give little benefit, so keep them out of the CDN. |
| ⏱️ **Cache expiry** | Not too long (stale) and not too short (constant origin reloads). |
| 🛟 **CDN fallback** | If the CDN is down, clients should fall back to the origin. |
| 🧹 **Invalidating files** | Use the vendor's **invalidation API**, or **object versioning** such as `image.png?v=2`. |

After adding CDN and cache: static files come from the CDN, and the cache reduces database load.

### ➕ Beyond the book

**Push vs pull CDN**

| | **Pull** (book's example) | **Push** |
|---|---|---|
| How content arrives | CDN fetches from origin on first request | You upload to the CDN ahead of time |
| Best for | Many files, unpredictable traffic | Few, big, known files (game patches, videos) |
| Storage use | Only requested files | Everything you push |

**Better versioning.** Put a content hash in the filename: `app.3f9a1c.js`. A changed file gets a new name, so you can cache it for a **year** and never need invalidation. Invalidation APIs are slow and often cost money.

**HTTP caching headers to know**

| Header | Meaning |
|---|---|
| `Cache-Control: max-age=31536000` | Cache for one year |
| `Cache-Control: no-store` | Never cache (private data) |
| `ETag` / `If-None-Match` | "Has it changed?" check, saves bandwidth |
| `Expires` | Older way to set expiry |

**More things a CDN gives you**

- Absorbs traffic spikes and **DDoS** attacks.
- **TLS** termination near the user.
- Compression, image resizing, video streaming (HLS/DASH).
- **Edge compute** (Cloudflare Workers, Lambda@Edge) for small logic near users.
- **Anycast** routing: many servers share one IP, and the network sends you to the nearest.

⚠️ Never cache **private or personalized** responses on a shared CDN without proper cache keys or headers.

---

## 9. Stateless web tier

### 📖 From the book

To scale the web tier horizontally, move **state** (such as **session data**) **out** of the web servers.

**Stateful server:** remembers client data between requests.
**Stateless server:** keeps nothing between requests. It reads state from a shared store.

```text
 STATEFUL (problem)                         STATELESS (solution)

 User A ──▶ Server 1 (has A's session)       User A ─┐
 User B ──▶ Server 2 (has B's session)       User B ─┼─▶ any server ──▶ [ Shared session store ]
 User C ──▶ Server 3 (has C's session)       User C ─┘      (Redis / NoSQL / DB)
 A request to the wrong server = login fails
```

**Sticky sessions** can force a user to the same server, but they:

- add overhead,
- make adding/removing servers harder,
- make server failures painful (the session is lost).

**Stateless design is simpler, more robust and scalable.** The shared store can be a relational DB, Memcached/Redis or NoSQL. The book picks **NoSQL** because it scales easily.

### Autoscaling

With no state on servers, you can **add or remove web servers automatically** based on traffic. This is **autoscaling**.

### ➕ Beyond the book

**What counts as state**

| State | Where to put it instead |
|---|---|
| Login session | Redis, DB, or a signed token (JWT) |
| Uploaded files | Object storage (S3), not local disk |
| In-memory counters or caches | Shared cache (Redis) |
| Scheduled jobs | A job scheduler or queue, so only one server runs them |

**Session store vs token (JWT)**

| | Server-side session in Redis | Signed token (JWT) |
|---|---|---|
| State lives in | The shared store | The client's token |
| Easy to revoke? | ✅ Delete the key | ❌ Hard until it expires |
| Network cost per request | One store lookup | None (verify signature) |
| Typical choice | Web apps needing control | APIs, microservices |

**Autoscaling basics**

- **Scale out** when CPU (or requests per second) stays above a limit, for example 70%.
- **Scale in** slowly to avoid flapping.
- Use a **cooldown period** and a **minimum** and **maximum** server count.
- New servers need a **warm-up** time. Pre-scale before known events (a sale).

**Stateless does not mean "no state anywhere".** The state moves to a layer designed to handle it. That layer (database, cache) is the one you now scale carefully.

🎤 **Interview tip:** "Keep the web tier stateless" is the first line of the book's summary. Say it early.

---

## 10. Data centers

### 📖 From the book

For users in many regions, run **multiple data centers**.

```text
              ┌────────────── geoDNS ──────────────┐
              │                                    │
        x% of traffic                        (100−x)% of traffic
              ▼                                    ▼
      [ US-East data center ]  ◀─replicate─▶ [ US-West data center ]
```

- **geoDNS** gives different IPs depending on the **user's location**, so people reach the **nearest** data center (for example 60% US-East, 40% US-West).
- If one data center fails, **100% of traffic** goes to the healthy one.

### Three technical challenges

| Challenge | Solution |
|---|---|
| **Traffic redirection** | geoDNS (and health-aware routing) |
| **Data synchronization** | Replicate data across data centers. Netflix uses asynchronous multi-data-center replication. |
| **Test and deployment** | Test at every location. Use **automated deployment** so all data centers stay identical. |

### ➕ Beyond the book

**Active-active vs active-passive**

| | **Active-active** | **Active-passive** (hot/warm/cold standby) |
|---|---|---|
| Serving traffic | All data centers | Only primary. Standby waits. |
| Utilization | High | Standby is idle |
| Failover speed | Instant | Slower |
| Data complexity | High (writes in many places, conflicts) | Lower |

**Key terms**

| Term | Meaning |
|---|---|
| **RTO** (Recovery Time Objective) | How long you can be down |
| **RPO** (Recovery Point Objective) | How much data you can lose (in time) |
| **Region** | A geographic area (for example us-east-1) |
| **Availability Zone (AZ)** | Separate data center inside a region |

A good baseline is **multi-AZ** inside one region. Add multi-region only when needed (latency, regulation, disaster recovery).

**Other routing options**

- **Latency-based routing** (pick the fastest, not the nearest).
- **Anycast** and **global load balancers**.
- Data residency laws (for example GDPR) can **force** data to stay in a region.

**Data sync trade-off:** cross-region replication is **asynchronous** in practice (the speed of light is a limit: US East to US West is about 60–70 ms one way). Be ready to explain that you accept **eventual consistency** between regions.

**DNS failover caveat:** DNS TTLs are cached, so failover through DNS can take minutes. Use a low TTL and health checks.

---

## 11. Message queue

### 📖 From the book

A **message queue** is a durable component that allows **asynchronous** communication. It works as a **buffer**.

```text
 Producers                          Consumers
 (publishers)   ┌───────────────┐   (subscribers)
 [ Web server ]─▶│ m3 │ m2 │ m1 │──▶ [ Worker 1 ]
 [ Web server ]─▶│               │──▶ [ Worker 2 ]
                └───────────────┘
```

- **Producer / publisher:** creates a message and puts it in the queue.
- **Consumer / subscriber:** takes messages and does the work.
- They are **decoupled**: the producer can post while the consumer is offline, and the consumer can read while the producer is offline.

**Example from the book: photo processing.** Cropping, sharpening and blurring are slow. The web server publishes a job and replies quickly. Workers process jobs in the background.

```text
 User uploads photo ─▶ Web server ─▶ [ Queue ] ─▶ Photo workers ─▶ Storage
                         │ replies "got it" immediately
```

Producers and consumers **scale independently**. If the queue grows, **add workers**. If it is mostly empty, **remove workers**.

### ➕ Beyond the book

**Why use a queue**

| Reason | Example |
|---|---|
| **Async work** | Sending email, resizing images, generating reports |
| **Load leveling** | Absorb a sudden spike, process at a steady pace |
| **Decoupling** | Services do not need each other online |
| **Reliability** | Retry failed work |
| **Fan-out** | One event, many consumers (pub/sub) |

**Queue vs topic (pub/sub)**

| | Queue | Topic |
|---|---|---|
| Each message goes to | **One** consumer | **Every** subscriber |
| Use | Task distribution | Event broadcasting |

**Delivery guarantees**

| Guarantee | Meaning | Risk |
|---|---|---|
| **At-most-once** | Sent at most once | May lose messages |
| **At-least-once** | Retried until acknowledged | **Duplicates** possible (most common) |
| **Exactly-once** | One effect | Very hard, usually built from at-least-once + idempotency |

**Idempotency** means processing the same message twice has the same result as once. Use a unique message ID and ignore ones you have already handled. This is an essential interview point.

**Other must-know ideas**

- **Acknowledgement (ack):** consumer confirms success. No ack = message returns to the queue.
- **Dead-letter queue (DLQ):** messages that keep failing go here for inspection.
- **Ordering:** a standard queue may not keep order. Kafka keeps order **within a partition**.
- **Backpressure:** if consumers are slower than producers, the queue grows. Monitor **queue depth** and **message age**.
- **Retries with exponential backoff** (wait 1s, 2s, 4s ...).

**Common tools**

| Tool | Style |
|---|---|
| **RabbitMQ** | Classic broker with routing |
| **Amazon SQS** | Managed simple queue |
| **Apache Kafka** | Distributed log, huge throughput, replayable |
| **Redis streams, Google Pub/Sub, Azure Service Bus** | Other options |

**Sync vs async rule of thumb:** if the user must see the result **right now**, do it synchronously. If not, queue it.

---

## 12. Logging, metrics, automation

### 📖 From the book

Optional for a small site, **essential** for a large business.

| Area | What to do |
|---|---|
| **Logging** | Watch error logs per server, or **centralize** them in one searchable place |
| **Metrics** | Collect: **host level** (CPU, memory, disk I/O), **aggregated** (whole DB tier, cache tier), **business** (daily active users, retention, revenue) |
| **Automation** | **Continuous integration (CI):** every code check-in is verified automatically. Automate **build, test, deploy**. |

The design now has the message queue plus logging, monitoring, metrics and automation tools.

### ➕ Beyond the book

**The three pillars of observability**

| Pillar | Question it answers | Tools |
|---|---|---|
| **Logs** | What happened? | ELK/OpenSearch, Loki, CloudWatch Logs |
| **Metrics** | How much, how fast, how healthy? | Prometheus + Grafana, Datadog, CloudWatch |
| **Traces** | Where did this request spend its time across services? | Jaeger, Zipkin, OpenTelemetry |

**Which metrics to watch (golden signals)**

| Signal | Example |
|---|---|
| **Latency** | p50, p95, p99 response time (the average hides slow users) |
| **Traffic** | Requests per second |
| **Errors** | 5xx rate |
| **Saturation** | CPU, memory, queue depth, DB connections |

**Alerting:** alert on **user impact** (error rate, latency), not on every CPU blip. Avoid alert fatigue.

**SLI, SLO, SLA**

| Term | Meaning | Example |
|---|---|---|
| **SLI** | A measurement | 99.2% of requests succeeded |
| **SLO** | Internal goal | 99.9% success per month |
| **SLA** | Contract with penalties | Refund if below 99.5% |

**Automation (CI/CD and more)**

- **CI:** build + test on every commit.
- **CD:** deploy automatically (**blue-green**, **canary**, **rolling** releases).
- **Infrastructure as Code:** Terraform, CloudFormation. Servers are created from code, not clicking.
- **Containers and orchestration:** Docker, Kubernetes.
- **Feature flags:** turn features on/off without deploying.
- **Runbooks and on-call:** a plan for when things break.

---

## 13. Database scaling and sharding

### 📖 From the book

As data grows, the database is overloaded. Two broad approaches:

### Vertical scaling (scale up)

Add CPU, RAM, disk. Cloud databases offer up to **24 TB of RAM**. Stack Overflow served over 10 million monthly visitors in 2013 with **one master database**.

Drawbacks:

- hardware **limits**
- bigger **SPOF risk**
- **high cost**

### Horizontal scaling = sharding

**Sharding** splits a big database into smaller parts called **shards**. All shards have the **same schema**, but each holds **different data**.

```text
                 user_id % 4
                      │
      ┌───────┬───────┼───────┬───────┐
      ▼       ▼       ▼       ▼
   Shard 0  Shard 1  Shard 2  Shard 3
   (id%4=0) (id%4=1) (id%4=2) (id%4=3)
```

Example: `user_id = 10` → `10 % 4 = 2` → **Shard 2**.

```python
def get_shard(user_id, shard_count=4):
    return user_id % shard_count
```

### The sharding key (partition key)

The **most important decision.** One or more columns that decide where data lives. Main rule: it must **distribute data evenly**. Here `user_id` is the key.

### Three problems sharding creates

| Problem | What it is | Solution |
|---|---|---|
| **Resharding** | A shard is full, or data is uneven, so you must change the function and **move data** | **Consistent hashing** (Chapter 5) |
| **Celebrity / hotspot key** | Katy Perry, Justin Bieber and Lady Gaga land on one shard and **overload** it | Give hot keys their own shard, and split that shard further |
| **Joins and de-normalization** | **Joins across shards** are hard | **De-normalize** so queries hit a single table |

The final design also moves some **non-relational** workloads to **NoSQL** to reduce database load.

### ➕ Beyond the book

**Try these before sharding.** Sharding is expensive and hard to undo. A sensible order:

```text
1. Add indexes and fix slow queries
2. Add a cache
3. Add read replicas
4. Scale the DB vertically
5. Move rarely-joined data to other stores (NoSQL, search)
6. Partition by function (vertical partitioning)
7. THEN shard
```

**Sharding strategies**

| Strategy | How | Pros | Cons |
|---|---|---|---|
| **Hash-based** (book) | `hash(key) % N` | Even spread | Changing `N` moves almost all data. Range queries are hard. |
| **Range-based** | Shard 1: A–F, Shard 2: G–M, ... or by date | Easy range queries | **Hotspots** (everyone writes to "today") |
| **Directory-based** | A lookup table says where each key lives | Flexible, easy to rebalance | The lookup table is a SPOF and a bottleneck |
| **Geo-based** | Shard by user region | Low latency, data residency | Uneven sizes |
| **Consistent hashing** | Keys and servers on a ring | Adding a shard moves only ~`1/N` of data | More complex |

**Why `hash % N` hurts:** change 4 shards to 5 and `id % 4` becomes `id % 5`, so most records now map to a **different** shard and must move. Consistent hashing fixes this.

**Other terms**

| Term | Meaning |
|---|---|
| **Vertical partitioning** | Split **columns** or whole tables by function (users DB, orders DB) |
| **Federation / functional partitioning** | Different databases for different features |
| **Horizontal partitioning** | Split **rows** (this is sharding) |
| **Cross-shard transactions** | Hard. Use sagas or two-phase commit, or avoid them by design. |
| **Global unique IDs** | Auto-increment per shard collides. Use UUIDs, Snowflake IDs (Chapter 7). |
| **Fan-out queries** | A query that must ask every shard is slow. Pick the key to avoid them. |

**Choosing a sharding key: checklist**

- High **cardinality** (many different values)
- **Even** distribution
- Matches your **most common query** (so most queries hit one shard)
- Not a value that **changes** over time
- Avoids hotspots (do not shard by timestamp alone)

**Shard-friendly alternatives:** managed distributed databases (Vitess, CockroachDB, Spanner, DynamoDB, Cassandra) handle sharding for you.

---

## 14. Millions of users and beyond

### 📖 From the book

Scaling is **iterative**. For more, you might **optimize** and split into **smaller services**. The chapter's summary:

| # | Principle |
|:-:|---|
| 1 | **Keep the web tier stateless** |
| 2 | **Build redundancy at every tier** |
| 3 | **Cache data as much as you can** |
| 4 | **Support multiple data centers** |
| 5 | **Host static assets in a CDN** |
| 6 | **Scale the data tier by sharding** |
| 7 | **Split tiers into individual services** |
| 8 | **Monitor your system and use automation tools** |

### ➕ Beyond the book

**Monolith vs microservices**

| | Monolith | Microservices |
|---|---|---|
| Deploy | One unit | Many small units |
| Scale | Everything together | Each service separately |
| Complexity | Low at first | Network calls, versioning, tracing |
| Team size fit | Small teams | Many teams |

Do not jump to microservices early. Split when teams or scaling needs demand it.

**Other techniques for the next level**

- **API gateway** (auth, rate limiting, routing in one place)
- **Service discovery**, **circuit breakers**, **retries with backoff**, **timeouts**
- **Rate limiting** (Chapter 4)
- **Search engines** (Elasticsearch) and **analytics stores** (data warehouse)
- **Read-optimized views / CQRS**
- **Reverse proxy** (Nginx) in front of app servers
- **Security:** HTTPS, authentication, input validation, secrets management

---

## 15. Cheat sheet and interview checklist

### 🧩 Component quick reference

| Component | Solves | Watch out for |
|---|---|---|
| **Load balancer** | Single web server, no failover | LB itself is a SPOF |
| **DB replication** | DB failover, read load | Replication lag, failover correctness |
| **Cache** | Slow, repeated DB reads | Stale data, stampede, eviction |
| **CDN** | Slow static content, global latency | Cost, invalidation |
| **Stateless web tier** | Cannot scale servers freely | Session store becomes critical |
| **Multi-data center** | Regional latency, disasters | Data sync, deployment consistency |
| **Message queue** | Slow tasks, tight coupling | Duplicates, ordering, backlog |
| **Sharding** | DB too big for one machine | Hotspots, resharding, joins |

### 🗣️ How to say it in an interview

1. Start simple: *"One server first, then I'll fix bottlenecks."*
2. For each component, state the **problem**, the **fix**, and the **trade-off**.
3. Ask: **who are the users, how many, how much read vs write, what latency, how much data?**
4. Always check for **SPOFs** at every tier.
5. Mention **monitoring** before you finish.
6. Do not over-engineer. Mention sharding only when the numbers justify it.

### ✅ Final design checklist

- [ ] DNS (and geoDNS if multi-region)
- [ ] CDN for static files
- [ ] Load balancer (redundant)
- [ ] Stateless web servers with autoscaling
- [ ] Shared session store
- [ ] Cache tier with TTL and eviction
- [ ] DB with master and replicas
- [ ] Sharding or NoSQL where needed
- [ ] Message queue and workers for async jobs
- [ ] Logging, metrics, alerts, CI/CD

### 🖼️ Final architecture (text version)

```text
                           ┌──────────┐
   User ──▶ DNS / geoDNS ─▶│   CDN    │ static files
     │                     └──────────┘
     ▼
 [ Load balancer ]
     │
     ├──▶ [ Web server ] ─┐
     ├──▶ [ Web server ] ─┼──▶ [ Cache (Redis) ]
     └──▶ [ Web server ] ─┤
                          ├──▶ [ Session / NoSQL store ]
                          ├──▶ [ Master DB ] ─▶ [ Replica DBs ] (sharded)
                          └──▶ [ Message queue ] ─▶ [ Workers ]

   Logging · Metrics · Alerts · CI/CD around everything
```

---

## 16. Practice questions

1. Why split the web tier and data tier?
2. Give two reasons horizontal scaling is preferred over vertical at large scale.
3. How does a load balancer improve availability? What is its own weakness and how do you fix it?
4. What happens when the **master** database goes down? Why is promotion tricky?
5. Explain cache-aside. What happens on a cache miss?
6. What is a cache stampede and how do you reduce it?
7. How do you update a file on a CDN before its TTL ends?
8. Why does a stateless web tier make autoscaling easy?
9. What does geoDNS do, and what are three challenges of multi-data-center setups?
10. Why use a message queue for photo processing?
11. What is a good sharding key? What is the celebrity problem?
12. Why is `user_id % N` a poor choice when `N` changes?

<details>
<summary><b>Click for short answers</b></summary>

1. So each tier scales independently.
2. No hard hardware ceiling, and redundancy (no single point of failure). Also cheaper per unit.
3. It spreads traffic and removes dead servers. Run two or more load balancers or use a managed one.
4. A replica is promoted, but it may be missing recent writes, so data may need recovery.
5. App checks cache, on miss reads the DB, stores the result in cache with a TTL, returns it.
6. Many requests hit the DB when a hot key expires. Use locking, jittered TTLs, early refresh.
7. Use the CDN's invalidation API or change the URL (a version or content hash).
8. Any server can handle any request, so servers can be added or removed freely.
9. Routes users by location. Challenges: traffic redirection, data synchronization, testing and deployment.
10. The job is slow. The queue lets the web server reply fast and lets workers scale separately.
11. A key with many distinct values that spreads data evenly and matches common queries. The celebrity problem is one shard overloaded by very popular keys.
12. Changing `N` remaps most keys and forces massive data movement. Consistent hashing avoids that.

</details>

---

## 🔗 Source and gaps

- **Source:** *System Design Interview: An Insider's Guide* (Alex Xu), Chapter 1, PDF pages 5–33. The book's figures are images, so the diagrams above are my text redraws of the same ideas.
- Sections marked **➕ Beyond the book** are additions from general system design knowledge, not from the PDF. They fill gaps such as caching strategies, load balancing algorithms, replication lag, delivery guarantees, sharding strategies and observability.

[📚 Index](README.md) · [Next: Chapter 2 ➡](ch02-back-of-the-envelope-estimation.md)
