<div align="center">

# 📖 Computer Systems, Networking and System Design Glossary

### Plain-language definitions with examples

![Terms](https://img.shields.io/badge/Terms-250%2B-blue)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-green)

[📚 System Design index](README.md)

</div>

---

## 🧭 How to use this glossary

- Terms are grouped by **topic** so related ideas sit together.
- Each entry has a **plain definition**, then an **example** or analogy where it helps.
- Use `Ctrl+F` to find a term.
- 🔗 *See also* points to related terms.

**Level tags:** 🟢 basic · 🟡 intermediate · 🔴 advanced

---

## 📑 Contents

| # | Section |
|:-:|---|
| 1 | [Computer fundamentals](#1-computer-fundamentals) |
| 2 | [Networking basics](#2-networking-basics) |
| 3 | [Web and HTTP](#3-web-and-http) |
| 4 | [Servers and infrastructure](#4-servers-and-infrastructure) |
| 5 | [Performance and capacity](#5-performance-and-capacity) |
| 6 | [Scalability and availability](#6-scalability-and-availability) |
| 7 | [Databases and storage](#7-databases-and-storage) |
| 8 | [Caching](#8-caching) |
| 9 | [Distributed systems](#9-distributed-systems) |
| 10 | [Messaging and async processing](#10-messaging-and-async-processing) |
| 11 | [APIs and communication styles](#11-apis-and-communication-styles) |
| 12 | [Security](#12-security) |
| 13 | [Cloud, containers and DevOps](#13-cloud-containers-and-devops) |
| 14 | [Observability and reliability](#14-observability-and-reliability) |
| 15 | [Architecture patterns](#15-architecture-patterns) |
| 16 | [Algorithms and data structures used in design](#16-algorithms-and-data-structures-used-in-design) |
| 17 | [Units, numbers and estimation](#17-units-numbers-and-estimation) |
| 18 | [Quick comparison tables](#18-quick-comparison-tables) |
| 19 | [One request, end to end](#19-one-request-end-to-end) |
| 20 | [A to Z index](#20-a-to-z-index) |

---

# 1. Computer fundamentals

### CPU (Central Processing Unit) 🟢
The chip that runs instructions. More **cores** means more things can run truly at the same time.
*Example:* an 8-core CPU can run 8 threads in parallel.

### Core / thread 🟢
A **core** is one processing unit inside a CPU. A **thread** is one sequence of instructions the core runs. One core can switch between many threads quickly.

### RAM (memory) 🟢
Fast, temporary storage. Contents are **lost when power goes off**. Programs and cached data live here.
*Example:* a server with 64 GB of RAM can hold 64 GB of cache in memory.

### Disk: HDD vs SSD 🟢
Permanent storage. **HDD** has spinning platters (slow, cheap). **SSD** uses flash chips (much faster). **NVMe** SSDs are even faster.
*Example:* reading from RAM takes about 100 nanoseconds. Reading from an SSD takes about 100 microseconds (1,000 times slower). A spinning disk seek takes about 10 milliseconds.

### Process 🟢
A running program with its own memory. *Example:* each Chrome tab or a Python script is a process.

### Thread vs process 🟡
Threads **share** memory inside one process (light, but risky). Processes have **separate** memory (safer, heavier).

### Concurrency vs parallelism 🟡
- **Concurrency:** dealing with many tasks at once by switching between them (one cook handling several dishes).
- **Parallelism:** doing many tasks at the very same time (several cooks).

### Context switch 🟡
The CPU stops one thread and starts another. It has a cost, so thousands of threads can slow a server.

### Blocking vs non-blocking I/O 🟡
- **Blocking:** the thread waits until the data arrives.
- **Non-blocking / async:** the thread starts the request and does other work, then handles the result when ready (Node.js, Nginx, async Python).

### I/O (input/output) 🟢
Reading or writing to anything outside the CPU: disk, network, keyboard. I/O is usually the slow part.

### CPU-bound vs I/O-bound 🟡
- **CPU-bound:** limited by computing power (video encoding, ML training).
- **I/O-bound:** limited by waiting for disk or network (most web apps).

### Operating system (OS) 🟢
Software that manages hardware and runs programs: Linux, Windows, macOS.

### Kernel 🟡
The core of the OS that controls CPU, memory, disk and network.

### File system 🟢
How files are organized on disk (ext4, NTFS).

### Virtual memory / swap 🟡
When RAM is full, the OS may move data to disk (swap). It works, but everything becomes very slow.

### Cache line, CPU cache (L1/L2/L3) 🔴
Tiny, very fast memory inside the CPU. L1 is smallest and fastest. Keeping data close to the CPU makes programs faster.

### Serialization / deserialization 🟢
Turning an object into bytes or text to store or send it (**serialize**), and turning it back (**deserialize**).
*Example:* a Python dict → JSON string → sent over the network → dict again.

### Common data formats 🟢
| Format | Notes |
|---|---|
| **JSON** | Readable text, most common for web APIs |
| **XML** | Older, verbose text format |
| **YAML** | Human-friendly config files |
| **CSV** | Rows of comma-separated values |
| **Protocol Buffers (protobuf)** | Compact binary format used by gRPC |
| **Avro, Parquet** | Binary formats for big data |

### Encoding (UTF-8, ASCII) 🟢
How text is turned into bytes. ASCII uses 1 byte per character. UTF-8 uses 1 to 4 bytes and supports all languages.

### API (Application Programming Interface) 🟢
A defined way for one program to talk to another. *Example:* a weather app calls a weather API to get today's forecast.

### Compression 🟡
Making data smaller (gzip, Brotli, zstd). Saves bandwidth and storage. Costs a little CPU.

### Hash function 🟡
Turns any input into a fixed-size number or string. Same input always gives the same output.
*Example:* `hash("hello") → 5d41402a...`. Used for lookups, checksums, passwords (with salt), and sharding.

### Checksum 🟡
A small value computed from data to detect corruption. If the checksum differs after transfer, the data changed.

---

# 2. Networking basics

### Network 🟢
Computers connected so they can share data.

### IP address 🟢
A number that identifies a device on a network.
- **IPv4:** `192.168.1.10` (about 4.3 billion addresses)
- **IPv6:** `2001:db8::1` (a vastly larger space)

### Public vs private IP 🟢
- **Public IP:** reachable from the internet.
- **Private IP:** only inside a local network (`10.x.x.x`, `172.16–31.x.x`, `192.168.x.x`).
*Example:* in a data center, web servers talk to each other over private IPs, and only the load balancer has a public IP.

### Port 🟢
A number that picks **which program** on a machine receives the data. IP is the building address, the port is the apartment number.

| Port | Used for |
|:-:|---|
| 80 | HTTP |
| 443 | HTTPS |
| 22 | SSH |
| 53 | DNS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 27017 | MongoDB |

### Protocol 🟢
A **set of rules** two computers follow to communicate, like a shared language and etiquette.
*Example:* HTTP defines how a browser asks for a page and how a server answers. Others: TCP, UDP, FTP, SMTP, WebSocket.

### OSI model and TCP/IP model 🟡
Layers that organize networking.

| Layer (OSI) | Job | Examples |
|:-:|---|---|
| 7 Application | What apps speak | HTTP, DNS, SMTP |
| 6 Presentation | Format, encryption | TLS, JSON |
| 5 Session | Manage conversations | |
| 4 Transport | Delivery between programs | **TCP, UDP** |
| 3 Network | Routing between networks | **IP** |
| 2 Data link | Between neighbouring devices | Ethernet, Wi-Fi, MAC |
| 1 Physical | Cables, radio | |

"L4 load balancer" and "L7 load balancer" refer to these layers.

### TCP (Transmission Control Protocol) 🟢
Reliable delivery. Sets up a connection, numbers packets, resends lost ones, keeps order.
*Used by:* HTTP/1.1, HTTP/2, databases, email.

### UDP (User Datagram Protocol) 🟢
Fast and simple. No connection, no guarantee of delivery or order.
*Used by:* video calls, live games, DNS, streaming.

| | TCP | UDP |
|---|---|---|
| Connection | Yes (handshake) | No |
| Reliable | Yes | No |
| Ordered | Yes | No |
| Speed | Slower | Faster |
| Example | Web page, bank transfer | Video call frame |

### TCP three-way handshake 🟡
How TCP starts a connection: `SYN → SYN-ACK → ACK`. It costs one round trip before data flows.

### Packet 🟢
A small chunk of data sent over a network. Big messages are split into packets and reassembled.

### Router 🟢
A device that forwards packets between networks.

### Switch 🟡
Connects devices **inside** one network.

### Gateway 🟡
The exit point from one network to another (your home router is the gateway to the internet).

### NAT (Network Address Translation) 🟡
Lets many private devices share one public IP. Your phone and laptop at home share your router's public IP.

### Subnet / CIDR 🟡
A smaller slice of a network. `10.0.1.0/24` means addresses `10.0.1.0` to `10.0.1.255` (256 addresses).

### VPN 🟢
An encrypted tunnel to a private network over the internet.

### DNS (Domain Name System) 🟢
The internet's phone book. Turns names (`google.com`) into IP addresses.
*Flow:* browser → local cache → resolver → root → TLD (`.com`) → authoritative server → IP back to you.

| DNS record | Meaning |
|:-:|---|
| **A** | name → IPv4 |
| **AAAA** | name → IPv6 |
| **CNAME** | name → another name (alias) |
| **MX** | mail server |
| **NS** | which servers are authoritative |
| **TXT** | text (verification, SPF) |

### DNS TTL 🟡
How long an answer may be cached. A low TTL means faster changes but more lookups.

### geoDNS 🟡
DNS that returns different IPs based on where the user is, so users reach the closest data center.

### Domain name / URL 🟢
- **Domain:** `example.com`
- **URL:** the full address `https://example.com:443/products?id=5#reviews`

```text
https://   example.com   :443   /products   ?id=5      #reviews
scheme     host          port   path         query     fragment
```

### Bandwidth 🟢
The **maximum amount of data** a connection can carry per second (Mbps or Gbps). Like the **width of a highway**.

### Throughput 🟡
The **actual amount** delivered per second. Always at or below bandwidth.

### Latency 🟢
The **time one request takes** to get a response, or one packet takes to travel. Measured in **milliseconds**. Like the **time to drive** from A to B, regardless of how wide the road is.
*Example:* ping from India to a US server is about 200 ms. Within one data center it is about 0.5 ms.

### Bandwidth vs latency vs throughput 🟢

| | Meaning | Highway analogy | Unit |
|---|---|---|---|
| **Bandwidth** | Maximum capacity | Number of lanes | Mbps, Gbps |
| **Throughput** | Real delivered rate | Cars actually passing per minute | Mbps, requests/s |
| **Latency** | Delay for one trip | Time to drive the route | ms |

A satellite link can have high bandwidth but high latency.

### RTT (Round-Trip Time) 🟡
Time for a request to go and the reply to come back. Ping measures it.

### Jitter 🟡
Variation in latency. Important for voice and video calls.

### Packet loss 🟡
Packets that never arrive. TCP resends them (adds delay). UDP does not.

### Congestion 🟡
Too much traffic for the network, causing delay and loss.

### CDN (Content Delivery Network) 🟢
Servers around the world that cache static files near users. See [section 8](#8-caching).

### Proxy 🟢
A middleman server.
- **Forward proxy:** sits in front of **clients** (hides the client; corporate filter, VPN).
- **Reverse proxy:** sits in front of **servers** (hides servers; Nginx, load balancing, TLS). Users do not know the real server.

### Firewall 🟢
Allows or blocks traffic using rules (for example "allow only port 443").

### Anycast 🔴
Many servers share the same IP and the network routes you to the nearest one. Used by DNS providers and CDNs.

### BGP 🔴
The protocol that exchanges routes between big networks on the internet.

### Peer-to-peer (P2P) 🟡
Computers talk to each other directly without a central server (BitTorrent).

---

# 3. Web and HTTP

### Client 🟢
The side that **asks**: a browser, mobile app, or another server.

### Server 🟢
A program (or a machine) that **answers** requests.

### Client-server model 🟢
Clients send requests, servers send responses.

### Web server 🟢
Software that receives HTTP requests and returns responses. It can serve **static files** (HTML, images) or pass requests to the application.
*Examples:* Nginx, Apache, IIS, Caddy.

### Application server 🟢
Runs your **business logic** (code) and talks to the database.
*Examples:* Tomcat, Gunicorn, Node.js with Express, Spring Boot.

### Web server vs application server 🟡

| | Web server | Application server |
|---|---|---|
| Job | Serve files, route, terminate TLS | Run app code |
| Content | Mostly static | Dynamic |
| Example | Nginx | Gunicorn (Python), Tomcat (Java) |

In practice they are often combined or Nginx sits in front of an app server.

### Frontend / backend 🟢
- **Frontend:** what the user sees (HTML, CSS, JavaScript, mobile UI).
- **Backend:** servers, logic, databases behind the scenes.

### HTTP (HyperText Transfer Protocol) 🟢
The protocol of the web: **request → response**. It is **stateless**: each request stands alone.

```text
Request:
GET /users/12 HTTP/1.1
Host: api.mysite.com
Accept: application/json

Response:
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 12, "name": "John"}
```

### HTTPS 🟢
HTTP **inside TLS encryption**. Port 443. Protects data from being read or changed on the way.

### HTTP methods 🟢

| Method | Purpose | Safe | Idempotent |
|---|---|:-:|:-:|
| **GET** | Read data | ✅ | ✅ |
| **POST** | Create / run an action | ❌ | ❌ |
| **PUT** | Replace a resource | ❌ | ✅ |
| **PATCH** | Partially update | ❌ | Usually not |
| **DELETE** | Remove | ❌ | ✅ |
| **HEAD** | Headers only | ✅ | ✅ |
| **OPTIONS** | What is allowed (CORS) | ✅ | ✅ |

### HTTP status codes 🟢

| Range | Meaning | Common codes |
|:-:|---|---|
| **1xx** | Info | 101 Switching Protocols |
| **2xx** | Success | 200 OK, 201 Created, 204 No Content |
| **3xx** | Redirect | 301 Moved Permanently, 302 Found, 304 Not Modified |
| **4xx** | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 429 Too Many Requests |
| **5xx** | Server error | 500 Internal Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout |

### HTTP headers 🟡
Extra information with a request or response: `Content-Type`, `Authorization`, `Cache-Control`, `User-Agent`, `Cookie`.

### Cookie 🟢
A small piece of data a server asks the browser to store and send back. Used for sessions and preferences.

### Session 🟢
Data the server remembers about a user between requests (for example "logged in"). Usually identified by a **session ID** in a cookie.

### Stateless vs stateful 🟢
- **Stateless:** the server keeps nothing between requests. Any server can answer any request.
- **Stateful:** the server remembers the client between requests.

### HTTP/1.1, HTTP/2, HTTP/3 🟡
| Version | Key idea |
|:-:|---|
| 1.1 | One request at a time per connection (keep-alive helps) |
| 2 | **Multiplexing**: many requests over one connection |
| 3 | Runs over **QUIC (UDP)**, faster connection setup, fewer stalls |

### Keep-alive 🟡
Reuse one TCP connection for many requests, avoiding repeated handshakes.

### TLS / SSL 🟡
Encryption for connections. **SSL** is the old name. A **certificate** proves the server's identity.

### WebSocket 🟡
A **two-way, long-lived** connection between client and server. Used for chat, live updates, games.

### Long polling / Server-Sent Events (SSE) 🟡
Ways to get server updates without WebSocket. **Long polling:** client asks and the server holds the request open until there is news. **SSE:** the server streams updates one-way.

### CORS (Cross-Origin Resource Sharing) 🟡
Browser rule: a page from `a.com` may call `b.com` only if `b.com` allows it with headers.

### Redirect 🟢
The server tells the client to go to another URL (301 permanent, 302 temporary).

### Static vs dynamic content 🟢
- **Static:** same file for everyone (images, CSS, JS). Easy to cache and put on a CDN.
- **Dynamic:** built per request (your feed, your cart).

### SPA / SSR / SSG 🟡
- **SPA:** single-page app, rendered in the browser.
- **SSR:** server renders HTML for each request.
- **SSG:** pages built ahead of time.

### REST / GraphQL / gRPC 🟡
See [section 11](#11-apis-and-communication-styles).

---

# 4. Servers and infrastructure

### Server 🟢
A computer (or program) that serves others. Usually runs 24/7.

### Data center 🟢
A building full of servers, power, cooling and networking.

### Region / Availability Zone (AZ) 🟡
- **Region:** a geographic area (for example `us-east-1`).
- **AZ:** a separate data center inside a region. Spreading across AZs protects against a single building failing.

### Node / instance / host 🟢
One machine or virtual machine in a cluster.

### Cluster 🟢
A group of machines working together as one system.

### Tier 🟢
A layer of the architecture: **web tier**, **application tier**, **data tier**, **cache tier**.

### Load balancer (LB) 🟢
Spreads incoming requests over several servers.
*Example:* 3 web servers behind one LB. Users see a single address.

| Algorithm | Idea |
|---|---|
| Round robin | Take turns |
| Weighted round robin | Stronger servers get more |
| Least connections | Server with fewest active connections |
| IP hash | Same client IP → same server |

### L4 vs L7 load balancer 🟡
- **L4:** routes by IP and port (fast, simple).
- **L7:** understands HTTP, routes by URL or header (smarter).

### Health check 🟡
The LB regularly asks `GET /health`. Servers that fail are removed from rotation.

### Reverse proxy 🟢
Receives client requests and forwards them to backend servers. Can do TLS, caching, compression, load balancing.

### API gateway 🟡
One front door for all APIs: authentication, rate limiting, routing, logging.

### Sticky session (session affinity) 🟡
The LB sends the same user to the same server every time. Easy, but hurts scaling and failover.

### Failover 🟢
Automatically switching to a backup when the main component fails.

### Redundancy 🟢
Having extra copies of components so one failure does not stop the system.

### Single point of failure (SPOF) 🟢
A component whose failure takes down the whole system. *Example:* one load balancer, one database, one cache server.

### Hot / warm / cold standby 🟡
| Type | State of backup | Failover time |
|---|---|---|
| **Hot** | Running and in sync | Seconds |
| **Warm** | Running, partly ready | Minutes |
| **Cold** | Off or empty | Longest |

### Active-active vs active-passive 🟡
- **Active-active:** all copies serve traffic.
- **Active-passive:** one serves, the other waits.

### Autoscaling 🟢
Adding or removing servers automatically based on load (CPU, requests).

### Provisioning / over-provisioning 🟡
Setting up resources. **Over-provisioning** means having more than needed as a safety buffer.

### Bare metal / VM / container / serverless 🟡

| Option | What it is |
|---|---|
| **Bare metal** | A whole physical machine |
| **VM** | A virtual computer on shared hardware |
| **Container** | Lightweight package of an app and its dependencies (Docker) |
| **Serverless** | You deploy functions, the cloud runs and scales them (AWS Lambda) |

### Edge server / edge computing 🟡
Servers close to users that run logic or cache content near them.

### On-premises vs cloud 🟢
- **On-prem:** you own and run the hardware.
- **Cloud:** you rent (AWS, Azure, GCP).

---

# 5. Performance and capacity

### Latency 🟢
Time for one operation. See [section 2](#latency-). Always think in **percentiles**, not just averages.

### Percentiles: p50, p95, p99 🟡
- **p50 (median):** half of the requests are faster than this.
- **p99:** 99% of requests are faster than this, so 1% are slower.
*Example:* average 100 ms can hide a p99 of 3 seconds. Slow tail requests hurt real users, so teams track p99.

### Tail latency 🔴
The slowest few percent of requests (p99, p99.9). In systems that call many services, tail latency adds up.

### Throughput 🟢
Work done per unit of time.
- **QPS / RPS:** queries or requests per second.
- **TPS:** transactions per second.
- **IOPS:** disk input/output operations per second.

### Response time vs latency 🟡
**Response time** is what the client sees: network + queue + processing. **Latency** often means the waiting delay only. People use them loosely, so clarify when asked.

### Load 🟢
How much work the system is asked to do (requests per second, users online).

### Concurrency (users) 🟡
How many requests are being handled at the same moment.

### Little's Law 🔴
`concurrent requests = arrival rate × average time in system`
*Example:* 1,000 req/s × 0.2 s = 200 requests in flight at once.

### Peak vs average load 🟡
Traffic is uneven. Design for **peak** (often 2–10× the average).

### Bottleneck 🟢
The slowest part that limits the whole system (a slow query, a single DB). Fix the bottleneck first.

### Utilization / saturation 🟡
Utilization is how busy a resource is (CPU 70%). Saturation is work waiting because the resource is full.

### Capacity planning 🟡
Estimating how much hardware you need for future load.

### Back-of-the-envelope estimation 🟢
Quick rough math to size a system. See [section 17](#17-units-numbers-and-estimation).

### Benchmark / load test / stress test 🟡
- **Benchmark:** measure performance on a defined test.
- **Load test:** simulate expected traffic.
- **Stress test:** push past limits to see where it breaks.

### Profiling 🟡
Measuring where a program spends time to find hot spots.

### Throttling 🟡
Deliberately limiting speed or requests to protect a system.

### Rate limiting 🟡
Capping requests per user or IP (for example 100 per minute). Returns **429 Too Many Requests** when exceeded.
Common algorithms: token bucket, leaky bucket, fixed window, sliding window.

### Backpressure 🔴
When a consumer is overloaded, it tells producers to slow down (or the queue fills) instead of crashing.

### Warm-up / cold start 🟡
A new server, cache or function is slow at first. **Cold start** is the delay of starting an idle serverless function.

### N+1 query problem 🟡
Making 1 query for a list, then N more queries for each item. *Example:* load 100 posts, then 100 separate queries for authors. Fix with a join or batch fetch.

---

# 6. Scalability and availability

### Scalability 🟢
How well a system handles **growing** load by adding resources.

### Vertical scaling (scale up) 🟢
Make one machine **bigger** (more CPU, RAM). Simple, but has a ceiling and is a SPOF.

### Horizontal scaling (scale out) 🟢
Add **more machines**. Needs a way to split work (load balancer, sharding).

### Availability 🟢
The percentage of time a system works. Often measured in **nines**.

| Availability | Downtime per year | Per month |
|:-:|:-:|:-:|
| 99% ("two nines") | ~3.65 days | ~7.3 hours |
| 99.9% ("three nines") | ~8.8 hours | ~43.8 min |
| 99.99% ("four nines") | ~52.6 min | ~4.4 min |
| 99.999% ("five nines") | ~5.3 min | ~26 s |

### Reliability 🟡
The system gives **correct** results consistently and keeps working despite faults.

### Durability 🟡
Once data is stored, it is **not lost**. Storage services advertise things like "eleven nines" durability.

### Availability vs reliability vs durability 🟡
- **Available:** can I use it right now?
- **Reliable:** does it work correctly over time?
- **Durable:** is my data still there tomorrow?

### Fault vs failure 🟡
A **fault** is one part misbehaving. A **failure** is the whole system not delivering. Good design tolerates faults so they do not become failures.

### Fault tolerance 🟡
Continuing to work when parts fail.

### High availability (HA) 🟢
Design aimed at very little downtime: redundancy, failover, no SPOFs.

### Disaster recovery (DR) 🟡
Plan to restore service after a major event (data center loss).

### RTO / RPO 🟡
- **RTO (Recovery Time Objective):** how long you can be down.
- **RPO (Recovery Point Objective):** how much data you can afford to lose, measured in time.
*Example:* RPO 5 min means backups or replicas must be no more than 5 minutes behind.

### SLI / SLO / SLA 🟡
| Term | Meaning | Example |
|---|---|---|
| **SLI** | Measured indicator | 99.95% of requests succeeded |
| **SLO** | Target you set | 99.9% success each month |
| **SLA** | Contract with consequences | Credit if below 99.5% |

### Elasticity 🟡
Scaling up **and down** automatically as demand changes.

### Graceful degradation 🟡
When something fails, the system keeps working with fewer features. *Example:* recommendations disappear but checkout still works.

### Circuit breaker 🟡
Stops calling a failing service for a while so it can recover and failures do not spread.
States: **closed** (normal) → **open** (calls blocked) → **half-open** (test a few calls).

### Retry, timeout, backoff 🟡
- **Timeout:** stop waiting after a limit.
- **Retry:** try again.
- **Exponential backoff:** wait longer each retry (1s, 2s, 4s) to avoid overload. Add **jitter** (random delay).

### Bulkhead 🔴
Isolate parts of the system (separate thread pools) so one failure cannot sink everything, like ship compartments.

### Cascading failure 🟡
One failure causes others in a chain reaction.

### Thundering herd 🟡
Many clients act at the same moment (for example after a cache expires or a server restarts) and overwhelm a service.

### Blast radius 🟡
How much of the system a failure affects. Smaller is better.

### Chaos engineering 🔴
Intentionally breaking things in a controlled way to test resilience (Netflix Chaos Monkey).

---

# 7. Databases and storage

### Database (DB) 🟢
Organized, persistent storage of data with ways to query it.

### DBMS 🟢
Software that manages a database (MySQL, PostgreSQL).

### Relational database (SQL / RDBMS) 🟢
Data in **tables** with rows and columns, linked by keys, queried with **SQL**.
*Examples:* MySQL, PostgreSQL, Oracle, SQL Server.

### NoSQL 🟢
"Not only SQL". Non-relational stores. Four main types:

| Type | Idea | Examples |
|---|---|---|
| **Key-value** | `key → value` | Redis, DynamoDB |
| **Document** | JSON-like documents | MongoDB, CouchDB |
| **Column-family** | Wide rows, high write volume | Cassandra, HBase |
| **Graph** | Nodes and relationships | Neo4j |

### Table, row, column 🟢
Table = collection. Row = one record. Column = one attribute.

### Primary key 🟢
A column (or columns) that **uniquely identifies** each row (`user_id`).

### Foreign key 🟢
A column that points to another table's primary key. *Example:* `orders.user_id → users.id`.

### Schema 🟢
The structure of the data: tables, columns, types.

### Index 🟡
A separate structure that makes lookups **fast**, like a book's index. Speeds up reads, slows writes slightly, uses space.
*Example:* without an index on `email`, finding a user scans the whole table. With it, the lookup is near-instant.

### B-tree / LSM-tree 🔴
Two main ways databases store data on disk. **B-tree** (MySQL, PostgreSQL): good for reads. **LSM-tree** (Cassandra, RocksDB): good for heavy writes.

### Query / SQL / join 🟢
**SQL** is the language to query relational data. A **join** combines rows from tables.

```sql
SELECT u.name, o.total
FROM users u
JOIN orders o ON o.user_id = u.id
WHERE o.total > 100;
```

### Normalization / denormalization 🟡
- **Normalization:** split data into tables to avoid duplication.
- **Denormalization:** duplicate some data on purpose to make reads fast (avoid joins). Common after sharding.

### Transaction 🟢
A group of operations that succeed or fail **together**. *Example:* moving money: subtract from A and add to B.

### ACID 🟡
| Letter | Meaning |
|:-:|---|
| **A**tomicity | All or nothing |
| **C**onsistency | Data rules always hold |
| **I**solation | Concurrent transactions do not interfere |
| **D**urability | Committed data survives crashes |

### Isolation levels 🔴
Read uncommitted, read committed, repeatable read, serializable. Higher level means safer but slower. Problems they prevent: **dirty read**, **non-repeatable read**, **phantom read**.

### Locking: optimistic vs pessimistic 🟡
- **Pessimistic:** lock the data before changing it.
- **Optimistic:** do not lock, check a version number when saving, retry if changed.

### Deadlock 🟡
Two transactions each wait for the other's lock forever. Databases detect and cancel one.

### BASE 🟡
*Basically Available, Soft state, Eventually consistent.* The trade-off many NoSQL systems make.

### CAP theorem 🟡
In a distributed system with a **partition** (network split) you must choose between **Consistency** and **Availability**.
- **CP:** reject some requests to stay correct.
- **AP:** keep answering, possibly with stale data.

### PACELC 🔴
Extension of CAP: if there is a Partition choose A or C, **Else** (normal operation) choose **L**atency or **C**onsistency.

### Consistency models 🟡
| Model | Meaning |
|---|---|
| **Strong** | Everyone sees the latest write immediately |
| **Eventual** | Replicas agree **after some time** |
| **Read-your-writes** | You always see your own updates |
| **Causal** | Related events are seen in order |

### Replication 🟢
Keeping **copies** of data on several servers.
- **Primary / leader / master:** takes writes.
- **Replica / follower / slave:** copies data, serves reads.

### Synchronous vs asynchronous replication 🟡
- **Sync:** primary waits for the replica (safe, slower).
- **Async:** primary does not wait (fast, replica may lag).

### Replication lag 🟡
The delay before a replica has the latest data. A user may read **stale** data from a replica.

### Sharding (partitioning) 🟢
Splitting data across multiple databases so each holds **part** of it.
*Example:* `user_id % 4` decides which of 4 shards stores the user.

### Shard key / partition key 🟡
The field used to decide the shard. Needs to spread data evenly.

### Hot spot / hot key 🟡
A shard or key that gets far more traffic than others (a celebrity account).

### Resharding 🟡
Moving data when the number of shards changes. **Consistent hashing** reduces the data moved.

### Vertical vs horizontal partitioning 🟡
- **Vertical:** split by columns or by feature (users DB, orders DB).
- **Horizontal:** split by rows (sharding).

### Data warehouse / data lake 🟡
- **Warehouse:** structured data for analytics (BigQuery, Redshift, Snowflake).
- **Lake:** raw data of any type in cheap storage (S3).

### OLTP vs OLAP 🟡
- **OLTP:** many small transactions (orders, logins).
- **OLAP:** large analytical queries (monthly revenue).

### ETL / ELT 🟡
Extract, transform, load: moving data from sources into a warehouse.

### Storage types 🟡

| Type | Idea | Example |
|---|---|---|
| **Block** | Raw disks attached to a server | AWS EBS |
| **File** | Shared folders | NFS, EFS |
| **Object** | Files as objects with IDs and metadata, accessed by HTTP | Amazon S3 |

### Blob 🟡
Binary large object (images, videos). Store blobs in **object storage**, store their URLs in the database.

### Backup / snapshot / point-in-time recovery 🟡
- **Backup:** a copy to restore from.
- **Snapshot:** state of data at one moment.
- **PITR:** restore to any chosen moment.
> Replication is **not** a backup: a mistaken delete replicates too.

### Connection pool 🟡
A set of reusable database connections, since opening one is expensive.

### Write-ahead log (WAL) 🔴
Changes are written to a log first, then to data files, so the database can recover after a crash.

### Full-text search 🟡
Searching words inside text, with ranking (Elasticsearch, OpenSearch, Solr). Uses an **inverted index**: `word → list of documents`.

### Time-series database 🟡
Optimized for data stamped with time (metrics): InfluxDB, Prometheus, TimescaleDB.

### Bloom filter 🔴
A compact structure that says "definitely not present" or "maybe present". Used to skip pointless lookups.

---

# 8. Caching

### Cache 🟢
Fast, temporary storage of results for quick reuse.
*Example:* store a user's profile in Redis for 5 minutes so the database is not hit every time.

### Cache hit / miss 🟢
- **Hit:** data found in cache.
- **Miss:** not found, must go to the source.
- **Hit ratio** = hits ÷ (hits + misses).

### TTL (Time to Live) 🟢
How long a cached item is valid before it expires.

### Eviction policy 🟢
What to remove when the cache is full: **LRU** (least recently used), **LFU** (least frequently used), **FIFO**.

### Cache-aside (lazy loading) 🟡
App checks the cache. On a miss, it reads the DB and fills the cache.

### Read-through / write-through / write-back / write-around 🟡

| Strategy | In one line |
|---|---|
| **Read-through** | The cache itself loads data on a miss |
| **Write-through** | Write to cache **and** DB together |
| **Write-back** | Write to cache, DB later (fast, risk of loss) |
| **Write-around** | Write to DB only, skip cache |

### Cache invalidation 🟡
Removing or updating cached data when the source changes. Notoriously hard.

### Stale data 🟢
Cached data that no longer matches the source.

### Cache stampede / penetration / avalanche 🟡

| Problem | Cause |
|---|---|
| **Stampede** | A hot key expires and many requests hit the DB at once |
| **Penetration** | Requests for non-existent keys always miss |
| **Avalanche** | Many keys expire together or the cache dies |

### In-memory cache 🟢
Cache in RAM: Redis, Memcached.

### Distributed cache 🟡
A cache spread over several servers.

### CDN 🟢
Cache of static files at **edge** locations near users.

### Origin 🟡
The real source server behind a CDN or cache.

### Browser cache / HTTP caching 🟡
The browser stores files per `Cache-Control` and `ETag` headers. `304 Not Modified` means "your copy is still fine".

### Memoization 🟡
Caching a function's result for given inputs inside a program.

---

# 9. Distributed systems

### Distributed system 🟢
Many computers working together that appear as **one** system to users.

### Node / peer 🟢
One participant machine.

### Network partition 🟡
The network splits so groups of nodes cannot talk to each other.

### Consensus 🔴
Several nodes agree on one value even if some fail. Algorithms: **Paxos**, **Raft**. Used in etcd, ZooKeeper, Consul.

### Leader election 🟡
Choosing one node to coordinate (for example the DB primary).

### Quorum 🟡
The minimum number of nodes that must agree. For N replicas a common rule is `W + R > N` (write count + read count) so reads overlap writes.
*Example:* N=3, W=2, R=2 → strong consistency.

### Split brain 🟡
Two parts of a cluster both believe they are the leader. Causes conflicting writes. Prevented with quorum and fencing.

### Eventual consistency 🟢
If no new writes occur, all replicas **eventually** show the same data.

### Strong consistency 🟡
After a write, every read sees it.

### Idempotency 🟡
Doing an operation many times has the same effect as once.
*Example:* "set balance to 100" is idempotent. "add 10" is not. A payment API uses an **idempotency key** so a retried request does not charge twice.

### Exactly-once / at-least-once / at-most-once 🟡
- **At-most-once:** may lose messages.
- **At-least-once:** may duplicate messages (most common; make consumers idempotent).
- **Exactly-once:** one effect only, difficult.

### Two-phase commit (2PC) 🔴
A protocol for a transaction across several databases: first all vote "prepare", then all commit. Safe but slow and blocking.

### Saga pattern 🔴
A long transaction broken into steps, each with a **compensating action** to undo it if a later step fails.
*Example:* book flight → book hotel → payment fails → cancel hotel → cancel flight.

### Consistent hashing 🟡
Places servers and keys on a **ring**. Adding or removing a server moves only a small fraction of keys. Used for caches and sharding.

### Gossip protocol 🔴
Nodes randomly share information with neighbours until everyone knows (Cassandra, Consul).

### Heartbeat 🟡
A regular "I'm alive" signal used to detect failures.

### Clock skew / logical clocks 🔴
Computer clocks differ. Distributed systems often use **logical clocks** (Lamport, vector clocks) to order events, not wall-clock time.

### Vector clock / CRDT 🔴
Tools to track causality and merge concurrent updates without conflicts (collaborative editing).

### Replication topologies 🟡
Single-leader, multi-leader, leaderless.

### Data locality 🟡
Keep computation close to the data to avoid slow network transfers.

### Fan-out / fan-in 🟡
- **Fan-out:** one request or event triggers many.
- **Fan-in:** many results are combined into one.
*Example:* posting a tweet fans out to followers' timelines.

### Service discovery 🟡
How services find each other's addresses automatically (Consul, Kubernetes DNS).

### Sidecar / service mesh 🔴
A helper container next to each service that handles networking, retries, security (Istio, Linkerd).

### Orchestration vs choreography 🔴
- **Orchestration:** one coordinator tells services what to do.
- **Choreography:** services react to events on their own.

---

# 10. Messaging and async processing

### Synchronous vs asynchronous 🟢
- **Sync:** caller waits for the answer.
- **Async:** caller continues and gets the result later.

### Message queue 🟢
A buffer that holds messages between **producers** and **consumers**.
*Example:* web server puts "resize photo 42" into the queue, a worker picks it up later.

### Producer / consumer 🟢
- **Producer (publisher):** creates messages.
- **Consumer (subscriber):** processes messages.

### Broker 🟡
The server that stores and delivers messages (RabbitMQ, Kafka, SQS).

### Topic / pub-sub 🟡
**Publish/subscribe:** a message published to a **topic** goes to **every** subscriber. A plain queue delivers each message to **one** consumer.

### Partition / consumer group 🟡
Kafka splits a topic into **partitions**. A **consumer group** shares the partitions so each message is handled once per group. Order is guaranteed **within** a partition.

### Acknowledgement (ack) 🟡
A consumer confirms it finished. No ack means the message is redelivered.

### Dead-letter queue (DLQ) 🟡
Where messages go after too many failed attempts, so you can inspect them.

### Event 🟢
A fact that happened ("OrderPlaced"). Events are usually immutable.

### Event-driven architecture 🟡
Services communicate by publishing and reacting to events.

### Event sourcing 🔴
Store the **sequence of events** as the truth, and rebuild current state from them.

### CQRS 🔴
Separate models for **writing** (commands) and **reading** (queries).

### Stream processing vs batch processing 🟡
- **Batch:** process big chunks on a schedule (nightly report).
- **Stream:** process data continuously as it arrives (fraud detection).

### Webhook 🟡
A callback: a service sends an HTTP request to **your** URL when something happens (payment succeeded).

### Cron job / scheduler 🟢
A task that runs at set times.

### Worker / background job 🟢
A process that handles tasks from a queue.

### Throughput vs ordering trade-off 🟡
Strict ordering limits parallelism. Many systems order only **within a key**.

---

# 11. APIs and communication styles

### REST 🟢
Architecture style using HTTP and **resources**: `GET /users/12`, `POST /users`, `DELETE /users/12`. Usually JSON, stateless.

### RPC / gRPC 🟡
**RPC:** call a function on another machine as if it were local. **gRPC:** a fast RPC framework using HTTP/2 and protobuf, popular between internal services.

### GraphQL 🟡
Clients ask for **exactly** the fields they need in one request. Avoids over-fetching.

### SOAP 🟡
Older XML-based API style.

### Endpoint 🟢
A URL where an API accepts requests (`/api/v1/orders`).

### Payload 🟢
The data carried in a request or response body.

### API versioning 🟡
Keeping old clients working: `/v1/users`, `/v2/users`.

### Pagination 🟡
Returning data in pages.
- **Offset:** `?page=3&limit=20` (simple, slow for big offsets).
- **Cursor:** `?after=abc123` (stable and fast).

### Rate limit headers 🟡
`X-RateLimit-Remaining`, `Retry-After`.

### Idempotency key 🟡
A unique ID the client sends so repeated requests are treated as one.

### Long polling / WebSocket / SSE / push notification 🟡
Ways to get updates from the server. See [section 3](#3-web-and-http).

### SDK 🟢
Library that makes calling an API easier.

### OpenAPI / Swagger 🟡
A standard to describe REST APIs.

---

# 12. Security

### Authentication (AuthN) 🟢
**Who are you?** Proving identity (password, fingerprint, token).

### Authorization (AuthZ) 🟢
**What can you do?** Permissions after identity is known.
*Example:* you log in (authentication), but only admins can delete users (authorization).

### Encryption 🟢
Scrambling data so only holders of a key can read it.
- **At rest:** stored data encrypted (disk, DB).
- **In transit:** data encrypted while travelling (TLS).

### Symmetric vs asymmetric encryption 🟡
- **Symmetric:** one shared key (AES). Fast.
- **Asymmetric:** public key + private key (RSA). Used for key exchange and signatures.

### Hashing vs encryption 🟡
Encryption can be **reversed** with a key. Hashing is **one-way**. Passwords are **hashed** (with salt), never stored in clear.

### Salt 🟡
Random data added before hashing a password so equal passwords get different hashes.

### Certificate / CA 🟡
A digital ID for a website, signed by a **Certificate Authority**, enabling HTTPS.

### OAuth 2.0 / OpenID Connect 🟡
Standards for **delegated login**: "Sign in with Google" without sharing your password.

### JWT (JSON Web Token) 🟡
A signed token that carries user claims. The server verifies the signature without a lookup. Hard to revoke before expiry.

### API key 🟢
A secret string identifying the calling app.

### SSO (Single Sign-On) 🟡
Log in once, access many apps.

### MFA / 2FA 🟢
Multi-factor: password plus a second proof (code from phone).

### RBAC / ABAC 🟡
Access based on **roles** (admin, editor) or on **attributes** (department, location).

### Least privilege 🟡
Give only the minimum access needed.

### Common attacks 🟡

| Attack | What it is | Defense |
|---|---|---|
| **SQL injection** | Malicious SQL in input | Parameterized queries |
| **XSS** | Injecting scripts into pages | Escape output, CSP |
| **CSRF** | Tricking a logged-in user's browser into an action | CSRF tokens, SameSite cookies |
| **DDoS** | Flood a service with traffic | CDN, rate limits, scrubbing |
| **Man-in-the-middle** | Intercepting traffic | TLS |
| **Brute force** | Guessing passwords | Rate limiting, lockout, MFA |

### Input validation / sanitization 🟢
Never trust user input. Check and clean it.

### Secrets management 🟡
Store passwords and keys in a vault (not in code): HashiCorp Vault, AWS Secrets Manager.

### WAF (Web Application Firewall) 🟡
Filters malicious HTTP traffic.

### Zero trust 🔴
Do not trust any request just because it is inside the network. Verify every request.

---

# 13. Cloud, containers and DevOps

### Cloud computing 🟢
Renting computing resources over the internet: IaaS, PaaS, SaaS.

| Model | You manage | Example |
|---|---|---|
| **IaaS** | OS and up | AWS EC2 |
| **PaaS** | Your code | Heroku, Elastic Beanstalk |
| **SaaS** | Nothing, just use it | Gmail, Slack |

### Virtual machine (VM) 🟢
A software computer running on a physical machine.

### Container 🟢
A lightweight, isolated package with an app and its dependencies. Starts in seconds, shares the host kernel.

### Docker 🟢
The most common container tool. An **image** is the blueprint, a **container** is a running copy.

### Kubernetes (K8s) 🟡
System that runs and manages many containers: scheduling, scaling, healing.
Key terms: **pod** (smallest unit), **deployment**, **service**, **node**, **cluster**.

### Serverless / FaaS 🟡
Run functions on demand without managing servers (AWS Lambda). Pay per execution.

### Infrastructure as Code (IaC) 🟡
Define servers and networks in code (Terraform, CloudFormation) so they are repeatable.

### CI / CD 🟢
- **CI (Continuous Integration):** build and test every change automatically.
- **CD (Continuous Delivery/Deployment):** release automatically.

### Deployment strategies 🟡

| Strategy | How it works |
|---|---|
| **Rolling** | Replace servers a few at a time |
| **Blue-green** | Run old (blue) and new (green) side by side, switch traffic |
| **Canary** | Send a small share of users to the new version first |
| **Feature flag** | Turn features on and off without deploying |

### Rollback 🟢
Return to the previous version after a bad release.

### Environment: dev, staging, production 🟢
Where code runs: development, a production-like test (staging), and the live system.

### DevOps / SRE 🟡
- **DevOps:** culture and practices joining development and operations.
- **SRE (Site Reliability Engineering):** applying software engineering to keep systems reliable.

### Multi-tenancy 🟡
One system serves many customers (tenants) with their data kept separate.

### Object storage / S3 🟡
Cheap, durable storage for files accessed by HTTP.

### VPC 🟡
Virtual Private Cloud: your own isolated network inside a cloud provider.

### Managed service 🟢
A cloud-run version of a tool (RDS for databases) so you do not operate it yourself.

### Vendor lock-in 🟡
Becoming dependent on one provider's special features.

---

# 14. Observability and reliability

### Observability 🟡
Understanding what is happening inside a system from its outputs: **logs, metrics, traces**.

### Logging 🟢
Recording events (`2026-12-12 10:01 ERROR payment failed user=42`). Use **structured logs** (JSON) and **centralize** them.

### Log levels 🟢
DEBUG < INFO < WARN < ERROR < FATAL.

### Metrics 🟢
Numbers over time: CPU %, request count, error rate.

### Tracing / distributed tracing 🟡
Following one request across many services, with timing per step. Each request carries a **trace ID**.

### Monitoring vs observability 🟡
Monitoring watches for **known** problems. Observability helps you investigate **unknown** ones.

### Golden signals 🟡
**Latency, traffic, errors, saturation.**

### RED and USE methods 🔴
- **RED** (for services): Rate, Errors, Duration.
- **USE** (for resources): Utilization, Saturation, Errors.

### Alert / on-call / pager 🟢
An automatic notification to the engineer on duty when something breaks.

### Dashboard 🟢
A screen of charts for system health (Grafana).

### Health check / heartbeat 🟢
A simple endpoint or signal showing that a service is alive.

### Incident / postmortem 🟡
An **incident** is an outage. A **postmortem** is a blameless write-up of what happened, why, and how to prevent it.

### MTTR / MTBF 🟡
- **MTTR:** mean time to recover (shorter is better).
- **MTBF:** mean time between failures (longer is better).

### Error budget 🔴
The amount of failure allowed by the SLO (99.9% availability allows about 43 minutes down per month). Spend it on shipping, stop shipping when it is used up.

### Runbook 🟡
Step-by-step instructions for handling a known problem.

---

# 15. Architecture patterns

### Monolith 🟢
The whole application as **one deployable unit**. Simple to start.

### Microservices 🟡
Many small, independently deployable services, each owning its data.

| | Monolith | Microservices |
|---|---|---|
| Deploy | All at once | Each separately |
| Scaling | Whole app | Per service |
| Complexity | Low | High (network, tracing, versioning) |
| Best for | Small teams, early stage | Large teams, large scale |

### Service-oriented architecture (SOA) 🟡
Older idea of reusable services; microservices are a finer-grained version.

### Layered (n-tier) architecture 🟢
Presentation → business logic → data layers.

### Three-tier architecture 🟢
Web tier, application tier, data tier.

### Event-driven architecture 🟡
Services react to events.

### Serverless architecture 🟡
Built on managed functions and services.

### Hexagonal / clean architecture 🔴
Business logic at the center, independent of frameworks and databases.

### MVC 🟢
Model-View-Controller: separate data, UI and control logic.

### Pub-sub / observer 🟡
Publishers announce, subscribers listen.

### Strangler fig pattern 🔴
Replace a legacy system piece by piece behind a facade.

### Backend for Frontend (BFF) 🔴
A separate backend per client type (mobile, web) tailored to its needs.

### Sidecar, ambassador, adapter 🔴
Helper-container patterns used in microservices.

### Master-slave / leader-follower 🟡
One node leads, others follow.

### Shared-nothing 🟡
Nodes do not share memory or disks, so scaling is easy.

### Idempotent consumer / outbox pattern 🔴
Techniques to publish events reliably alongside a database write.

### Twelve-factor app 🔴
Guidelines for cloud apps (config in environment, stateless processes, logs as streams).

### Domain-driven design (DDD) 🔴
Model software around the business domain with bounded contexts.

---

# 16. Algorithms and data structures used in design

### Hash table (dictionary) 🟢
Key → value with O(1) average lookup.

### Linked list / queue / stack 🟢
Basic structures. Queue is FIFO, stack is LIFO.

### Heap / priority queue 🟡
Always gives the smallest or largest item first. Used for scheduling and top-K.

### Tree / B-tree / trie 🟡
- **Tree:** hierarchy.
- **B-tree:** database indexes.
- **Trie:** prefix tree for autocomplete.

### Graph 🟡
Nodes and edges (friends network, road map).

### Big-O notation 🟢
How cost grows with input size: O(1), O(log n), O(n), O(n log n), O(n²).

### Consistent hashing 🟡
See [section 9](#consistent-hashing-).

### LRU cache 🟡
Evicts the least recently used item. Built from a hash map + doubly linked list for O(1) operations.

### Bloom filter 🔴
See [section 7](#bloom-filter-).

### HyperLogLog 🔴
Estimates the number of **distinct** items using tiny memory (unique visitors).

### Count-min sketch 🔴
Approximate frequency counting for huge streams.

### Rate limiting algorithms 🟡

| Algorithm | Idea |
|---|---|
| **Token bucket** | Tokens refill over time. A request spends a token. Allows bursts. |
| **Leaky bucket** | Requests leave at a constant rate. Smooths traffic. |
| **Fixed window** | Count per time window. Edge bursts possible. |
| **Sliding window** | Smoother window counting. |

### Load balancing algorithms 🟡
Round robin, least connections, IP hash, consistent hashing.

### Unique ID generation 🟡
UUID, database auto-increment, **Snowflake IDs** (time + machine + sequence).

### Geohash / quadtree 🔴
Ways to index locations for "nearby" searches.

### Merkle tree 🔴
Tree of hashes to quickly find differences between two copies of data.

### Sorting and searching 🟢
Binary search O(log n). Merge sort O(n log n).

---

# 17. Units, numbers and estimation

### Data size units (powers of two) 🟢

| Unit | Approx. size | Exact power |
|---|---|---|
| 1 KB (kilobyte) | thousand bytes | 2^10 = 1,024 |
| 1 MB (megabyte) | million bytes | 2^20 |
| 1 GB (gigabyte) | billion bytes | 2^30 |
| 1 TB (terabyte) | trillion bytes | 2^40 |
| 1 PB (petabyte) | quadrillion bytes | 2^50 |

A **byte** = 8 **bits**. Bandwidth is usually in **bits** per second (Mbps), file sizes in **bytes** (MB). 100 Mbps ≈ 12.5 MB/s.

### Time units 🟢

| Unit | Seconds |
|---|---|
| 1 millisecond (ms) | 10⁻³ |
| 1 microsecond (µs) | 10⁻⁶ |
| 1 nanosecond (ns) | 10⁻⁹ |

### Latency numbers worth remembering (approximate) 🟡

| Operation | Time |
|---|---|
| CPU cache access | ~1 ns |
| Main memory read | ~100 ns |
| SSD random read | ~100 µs |
| Network round trip in the same data center | ~0.5 ms |
| Disk seek (HDD) | ~10 ms |
| Round trip California → Netherlands | ~150 ms |

Takeaways: **memory is fast, disk is slow**, **avoid cross-region calls when you can**, **compress before sending**.

### Seconds in common periods 🟢

| Period | Seconds |
|---|---|
| 1 day | 86,400 (round to ~100,000) |
| 1 month | ~2.6 million |
| 1 year | ~31.5 million |

### Estimation formulas 🟡

```text
QPS            = daily requests / 86,400
Peak QPS       = QPS × (2 to 5)
Storage/year   = records per day × size per record × 365
Bandwidth      = QPS × size per request
```

**Worked example:** 10 million daily active users, each makes 10 requests a day.

```text
Requests/day = 10M × 10 = 100M
QPS          = 100M / 86,400 ≈ 1,160  (≈ 1,200)
Peak QPS     = 1,200 × 3 ≈ 3,600
If each response is 20 KB:
Bandwidth    = 1,200 × 20 KB ≈ 24 MB/s ≈ 190 Mbps
```

### Read/write ratio 🟡
How many reads for each write. Social feeds are read-heavy (100:1). Logging systems are write-heavy.

### DAU / MAU 🟢
Daily / monthly **active users**.

### Rule of thumb for availability math 🟡
Components **in series** multiply their availability (two 99.9% parts give ~99.8%). Components **in parallel** (redundant) improve it.

---

# 18. Quick comparison tables

### SQL vs NoSQL

| | SQL | NoSQL |
|---|---|---|
| Schema | Fixed | Flexible |
| Joins | Yes | Usually no |
| Transactions | Strong ACID | Varies, often limited |
| Scaling | Vertical first, shard later | Built for horizontal |
| Best for | Structured, relational data | Huge scale, simple access patterns |

### TCP vs UDP vs HTTP vs WebSocket

| | Layer | Connection | Use |
|---|---|---|---|
| TCP | Transport | Reliable stream | Base for HTTP, DBs |
| UDP | Transport | No guarantee | Video, games, DNS |
| HTTP | Application | Request/response | Web, APIs |
| WebSocket | Application | Two-way persistent | Chat, live data |

### Forward vs reverse proxy

| | Forward | Reverse |
|---|---|---|
| Sits in front of | Clients | Servers |
| Hides | Client identity | Server identity |
| Example | Corporate proxy, VPN | Nginx, CDN |

### Load balancer vs reverse proxy vs API gateway

| | Main job |
|---|---|
| **Load balancer** | Spread traffic across servers |
| **Reverse proxy** | Front door for servers (TLS, caching, routing) |
| **API gateway** | Reverse proxy plus auth, rate limits, API management |

### Queue vs pub/sub vs stream

| | Delivery | Typical tool |
|---|---|---|
| Queue | Each message to **one** consumer | SQS, RabbitMQ |
| Pub/sub | Each message to **all** subscribers | SNS, Google Pub/Sub |
| Stream/log | Ordered, **replayable** log | Kafka |

### Container vs VM

| | VM | Container |
|---|---|---|
| Includes | Full OS | App + libraries, shares host OS |
| Size | GBs | MBs |
| Start time | Minutes | Seconds |
| Isolation | Strong | Lighter |

### Cache strategies

| Strategy | Read | Write | Risk |
|---|---|---|---|
| Cache-aside | App fills cache | Write DB, delete cache | Brief stale data |
| Write-through | | Cache + DB together | Slower writes |
| Write-back | | Cache first | Data loss on crash |

---

# 19. One request, end to end

What really happens when you open `https://shop.example.com/products/42`:

```text
1.  Browser checks its own cache and the OS cache.
2.  DNS lookup: shop.example.com → 203.0.113.10 (geoDNS picks the nearest data center).
3.  TCP handshake with the server's IP (port 443).
4.  TLS handshake: certificate check, encryption keys agreed.
5.  Browser sends: GET /products/42 (HTTP over TLS).
6.  CDN edge: static files (images, JS, CSS) answered from cache if present.
7.  Load balancer receives the dynamic request, picks a healthy web server.
8.  Web/app server (stateless) reads the session from Redis.
9.  App checks the cache (Redis) for product 42.
        hit  → use it
        miss → query the database replica, then store the result in cache.
10. For slow work (send email, update analytics) the app puts a message in a queue.
11. The server returns JSON/HTML with a status code (200 OK).
12. Browser renders the page, loading images from the CDN.
13. Logs, metrics and traces are recorded at every step.
```

```text
 Browser → DNS → CDN / Load balancer → Web servers → Cache → DB (replicas)
                                              └──→ Message queue → Workers
```

---

# 20. A to Z index

| | Terms |
|:-:|---|
| **A** | [ACID](#acid-), [Active-active](#active-active-vs-active-passive-), [API](#api-application-programming-interface-), [API gateway](#api-gateway-), [Authentication](#authentication-authn-), [Authorization](#authorization-authz-), [Autoscaling](#autoscaling-), [Availability](#availability-) |
| **B** | [Backpressure](#backpressure-), [Bandwidth](#bandwidth-), [BASE](#base-), [Bloom filter](#bloom-filter-), [Bottleneck](#bottleneck-) |
| **C** | [Cache](#cache-), [CAP theorem](#cap-theorem-), [CDN](#cdn-content-delivery-network-), [Circuit breaker](#circuit-breaker-), [Cluster](#cluster-), [Consensus](#consensus-), [Consistent hashing](#consistent-hashing-), [Container](#container-), [Cookie](#cookie-), [CORS](#cors-cross-origin-resource-sharing-) |
| **D** | [Data center](#data-center-), [Dead-letter queue](#dead-letter-queue-dlq-), [DNS](#dns-domain-name-system-), [Docker](#docker-), [Durability](#durability-) |
| **E** | [Eventual consistency](#eventual-consistency-), [Eviction policy](#eviction-policy-), [Event-driven](#event-driven-architecture-) |
| **F** | [Failover](#failover-), [Fault tolerance](#fault-tolerance-), [Firewall](#firewall-) |
| **G** | [GraphQL](#graphql-), [gRPC](#rpc--grpc-), [geoDNS](#geodns-) |
| **H** | [Hash function](#hash-function-), [Health check](#health-check-), [High availability](#high-availability-ha-), [HTTP](#http-hypertext-transfer-protocol-), [HTTPS](#https-) |
| **I** | [Idempotency](#idempotency-), [Index](#index-), [IP address](#ip-address-) |
| **J** | [JSON](#common-data-formats-), [JWT](#jwt-json-web-token-) |
| **K** | [Kubernetes](#kubernetes-k8s-) |
| **L** | [Latency](#latency-), [Load balancer](#load-balancer-lb-), [Logging](#logging-) |
| **M** | [Message queue](#message-queue-), [Metrics](#metrics-), [Microservices](#microservices-), [Monolith](#monolith-) |
| **N** | [NAT](#nat-network-address-translation-), [NoSQL](#nosql-) |
| **O** | [OAuth](#oauth-20--openid-connect-), [Observability](#observability-) |
| **P** | [Percentiles](#percentiles-p50-p95-p99-), [Port](#port-), [Protocol](#protocol-), [Proxy](#proxy-) |
| **Q** | [Quorum](#quorum-) |
| **R** | [Rate limiting](#rate-limiting-), [Replication](#replication-), [REST](#rest-), [Reverse proxy](#reverse-proxy-) |
| **S** | [Saga](#saga-pattern-), [Scalability](#scalability-), [Sharding](#sharding-partitioning-), [SLA/SLO/SLI](#sli--slo--sla-), [SPOF](#single-point-of-failure-spof-), [Stateless](#stateless-vs-stateful-) |
| **T** | [TCP](#tcp-transmission-control-protocol-), [Throughput](#throughput-), [TLS](#tls--ssl-), [Transaction](#transaction-), [TTL](#ttl-time-to-live-) |
| **U** | [UDP](#udp-user-datagram-protocol-), [URL](#domain-name--url-) |
| **V** | [Vertical scaling](#vertical-scaling-scale-up-), [VM](#virtual-machine-vm-) |
| **W** | [Web server](#web-server-), [WebSocket](#websocket-) |

> Anchor links depend on your Markdown viewer. If one does not jump, use `Ctrl+F` with the term name.

---

## ➕ How to grow this glossary

When you meet a new term in a chapter, add it under the right section with:

1. A one-line **plain definition**.
2. A short **example or analogy**.
3. A **level tag** (🟢 🟡 🔴).

[📚 System Design index](README.md)
