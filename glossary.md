<div align="center">

# 📖 Computer Systems, Networking & System Design Glossary

### *Every term explained in plain language, with examples*

![Terms](https://img.shields.io/badge/Terms-349-blue?style=for-the-badge)
![Sections](https://img.shields.io/badge/Sections-20-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner%20→%20Advanced-green?style=for-the-badge)

🟦🟩🟨🟧🟥🟪🟦🟩🟨🟧🟥🟪🟦🟩🟨🟧🟥🟪

[📚 System Design index](SD/README.md)

</div>

---

## 🧭 How to read this glossary

| | |
|---|---|
| Heading icon | The colour tells you the level of the term (see below) |
| Spacing | Each term has its own heading, a plain definition, and a line under it |
| 💡 Example | A short example or analogy, where it helps |
| 🟢 | Basic. Know this first |
| 🟡 | Intermediate. Needed for design discussions |
| 🔴 | Advanced. Good to know, asked in deeper interviews |
| 🔎 Find a term | Use the [A to Z index](#20-a-to-z-index) or `Ctrl+F` |

---

## 📑 Contents

| # | | Section | Terms |
|:-:|:-:|---|:-:|
| 1 | 💻 | [Computer fundamentals](#1-computer-fundamentals) | 23 |
| 2 | 🌐 | [Networking basics](#2-networking-basics) | 34 |
| 3 | 🕸️ | [Web and HTTP](#3-web-and-http) | 25 |
| 4 | 🖥️ | [Servers and infrastructure](#4-servers-and-infrastructure) | 22 |
| 5 | ⚡ | [Performance and capacity](#5-performance-and-capacity) | 20 |
| 6 | 📈 | [Scalability and availability](#6-scalability-and-availability) | 22 |
| 7 | 🗄️ | [Databases and storage](#7-databases-and-storage) | 40 |
| 8 | 🚀 | [Caching](#8-caching) | 15 |
| 9 | 🔗 | [Distributed systems](#9-distributed-systems) | 24 |
| 10 | 📨 | [Messaging and async processing](#10-messaging-and-async-processing) | 17 |
| 11 | 🔌 | [APIs and communication styles](#11-apis-and-communication-styles) | 13 |
| 12 | 🔐 | [Security](#12-security) | 19 |
| 13 | ☁️ | [Cloud, containers and DevOps](#13-cloud-containers-and-devops) | 17 |
| 14 | 🔭 | [Observability and reliability](#14-observability-and-reliability) | 15 |
| 15 | 🏛️ | [Architecture patterns](#15-architecture-patterns) | 18 |
| 16 | 🧮 | [Algorithms and data structures used in design](#16-algorithms-and-data-structures-used-in-design) | 17 |
| 17 | 📏 | [Units, numbers and estimation](#17-units-numbers-and-estimation) | 8 |
| 18 | ⚖️ | [Quick comparison tables](#18-quick-comparison-tables) | tables |
| 19 | 🔄 | [One request, end to end](#19-one-request-end-to-end) | walkthrough |
| 20 | 🔤 | [A to Z index](#20-a-to-z-index) | 349 |

---

🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦

# 1. Computer fundamentals

> 💻 *What a computer is made of and how programs run.*

<details>
<summary><b>📌 Terms in this section (23)</b></summary>

🟢 CPU · 🟢 Core / thread · 🟢 RAM · 🟢 Disk: HDD vs SSD · 🟢 Process · 🟡 Thread vs process · 🟡 Concurrency vs parallelism · 🟡 Context switch · 🟡 Blocking vs non-blocking I/O · 🟢 I/O · 🟡 CPU-bound vs I/O-bound · 🟢 Operating system · 🟡 Kernel · 🟢 File system · 🟡 Virtual memory / swap · 🔴 Cache line, CPU cache · 🟢 Serialization / deserialization · 🟢 Common data formats · 🟢 Encoding · 🟢 API · 🟡 Compression · 🟡 Hash function · 🟡 Checksum

</details>


<a id="term-cpu-central-processing-unit"></a>

### 🟢 CPU (Central Processing Unit)

The chip that runs instructions. More **cores** means more things can run truly at the same time.

💡 **Example:** an 8-core CPU can run 8 threads in parallel.

---


<a id="term-core-thread"></a>

### 🟢 Core / thread

A **core** is one processing unit inside a CPU. A **thread** is one sequence of instructions the core runs. One core can switch between many threads quickly.

---


<a id="term-ram-memory"></a>

### 🟢 RAM (memory)

Fast, temporary storage. Contents are **lost when power goes off**. Programs and cached data live here.

💡 **Example:** a server with 64 GB of RAM can hold 64 GB of cache in memory.

---


<a id="term-disk-hdd-vs-ssd"></a>

### 🟢 Disk: HDD vs SSD

Permanent storage. **HDD** has spinning platters (slow, cheap). **SSD** uses flash chips (much faster). **NVMe** SSDs are even faster.

💡 **Example:** reading from RAM takes about 100 nanoseconds. Reading from an SSD takes about 100 microseconds (1,000 times slower). A spinning disk seek takes about 10 milliseconds.

---


<a id="term-process"></a>

### 🟢 Process

A running program with its own memory. *Example:* each Chrome tab or a Python script is a process.

---


<a id="term-thread-vs-process"></a>

### 🟡 Thread vs process

Threads **share** memory inside one process (light, but risky). Processes have **separate** memory (safer, heavier).

---


<a id="term-concurrency-vs-parallelism"></a>

### 🟡 Concurrency vs parallelism

- **Concurrency:** dealing with many tasks at once by switching between them (one cook handling several dishes).
- **Parallelism:** doing many tasks at the very same time (several cooks).

---


<a id="term-context-switch"></a>

### 🟡 Context switch

The CPU stops one thread and starts another. It has a cost, so thousands of threads can slow a server.

---


<a id="term-blocking-vs-non-blocking-i-o"></a>

### 🟡 Blocking vs non-blocking I/O

- **Blocking:** the thread waits until the data arrives.
- **Non-blocking / async:** the thread starts the request and does other work, then handles the result when ready (Node.js, Nginx, async Python).

---


<a id="term-i-o-input-output"></a>

### 🟢 I/O (input/output)

Reading or writing to anything outside the CPU: disk, network, keyboard. I/O is usually the slow part.

---


<a id="term-cpu-bound-vs-i-o-bound"></a>

### 🟡 CPU-bound vs I/O-bound

- **CPU-bound:** limited by computing power (video encoding, ML training).
- **I/O-bound:** limited by waiting for disk or network (most web apps).

---


<a id="term-operating-system-os"></a>

### 🟢 Operating system (OS)

Software that manages hardware and runs programs: Linux, Windows, macOS.

---


<a id="term-kernel"></a>

### 🟡 Kernel

The core of the OS that controls CPU, memory, disk and network.

---


<a id="term-file-system"></a>

### 🟢 File system

How files are organized on disk (ext4, NTFS).

---


<a id="term-virtual-memory-swap"></a>

### 🟡 Virtual memory / swap

When RAM is full, the OS may move data to disk (swap). It works, but everything becomes very slow.

---


<a id="term-cache-line-cpu-cache-l1-l2-l3"></a>

### 🔴 Cache line, CPU cache (L1/L2/L3)

Tiny, very fast memory inside the CPU. L1 is smallest and fastest. Keeping data close to the CPU makes programs faster.

---


<a id="term-serialization-deserialization"></a>

### 🟢 Serialization / deserialization

Turning an object into bytes or text to store or send it (**serialize**), and turning it back (**deserialize**).

💡 **Example:** a Python dict → JSON string → sent over the network → dict again.

---


<a id="term-common-data-formats"></a>

### 🟢 Common data formats

| Format | Notes |
|---|---|
| **JSON** | Readable text, most common for web APIs |
| **XML** | Older, verbose text format |
| **YAML** | Human-friendly config files |
| **CSV** | Rows of comma-separated values |
| **Protocol Buffers (protobuf)** | Compact binary format used by gRPC |
| **Avro, Parquet** | Binary formats for big data |

---


<a id="term-encoding-utf-8-ascii"></a>

### 🟢 Encoding (UTF-8, ASCII)

How text is turned into bytes. ASCII uses 1 byte per character. UTF-8 uses 1 to 4 bytes and supports all languages.

---


<a id="term-api-application-programming-interface"></a>

### 🟢 API (Application Programming Interface)

A defined way for one program to talk to another. *Example:* a weather app calls a weather API to get today's forecast.

---


<a id="term-compression"></a>

### 🟡 Compression

Making data smaller (gzip, Brotli, zstd). Saves bandwidth and storage. Costs a little CPU.

---


<a id="term-hash-function"></a>

### 🟡 Hash function

Turns any input into a fixed-size number or string. Same input always gives the same output.

💡 **Example:** `hash("hello") → 5d41402a...`. Used for lookups, checksums, passwords (with salt), and sharding.

---


<a id="term-checksum"></a>

### 🟡 Checksum

A small value computed from data to detect corruption. If the checksum differs after transfer, the data changed.

---

[⬆ Back to contents](#-contents)

---

🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩

# 2. Networking basics

> 🌐 *How machines find and talk to each other.*

<details>
<summary><b>📌 Terms in this section (34)</b></summary>

🟢 Network · 🟢 IP address · 🟢 Public vs private IP · 🟢 Port · 🟢 Protocol · 🟡 OSI model and TCP/IP model · 🟢 TCP · 🟢 UDP · 🟡 TCP three-way handshake · 🟢 Packet · 🟢 Router · 🟡 Switch · 🟡 Gateway · 🟡 NAT · 🟡 Subnet / CIDR · 🟢 VPN · 🟢 DNS · 🟡 DNS TTL · 🟡 geoDNS · 🟢 Domain name / URL · 🟢 Bandwidth · 🟡 Throughput · 🟢 Latency · 🟢 Bandwidth vs latency vs throughput · 🟡 RTT · 🟡 Jitter · 🟡 Packet loss · 🟡 Congestion · 🟢 CDN · 🟢 Proxy · 🟢 Firewall · 🔴 Anycast · 🔴 BGP · 🟡 Peer-to-peer

</details>


<a id="term-network"></a>

### 🟢 Network

Computers connected so they can share data.

---


<a id="term-ip-address"></a>

### 🟢 IP address

A number that identifies a device on a network.
- **IPv4:** `192.168.1.10` (about 4.3 billion addresses)
- **IPv6:** `2001:db8::1` (a vastly larger space)

---


<a id="term-public-vs-private-ip"></a>

### 🟢 Public vs private IP

- **Public IP:** reachable from the internet.
- **Private IP:** only inside a local network (`10.x.x.x`, `172.16–31.x.x`, `192.168.x.x`).

💡 **Example:** in a data center, web servers talk to each other over private IPs, and only the load balancer has a public IP.

---


<a id="term-port"></a>

### 🟢 Port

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

---


<a id="term-protocol"></a>

### 🟢 Protocol

A **set of rules** two computers follow to communicate, like a shared language and etiquette.

💡 **Example:** HTTP defines how a browser asks for a page and how a server answers. Others: TCP, UDP, FTP, SMTP, WebSocket.

---


<a id="term-osi-model-and-tcp-ip-model"></a>

### 🟡 OSI model and TCP/IP model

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

---


<a id="term-tcp-transmission-control-protocol"></a>

### 🟢 TCP (Transmission Control Protocol)

Reliable delivery. Sets up a connection, numbers packets, resends lost ones, keeps order.

💡 **Used by:** HTTP/1.1, HTTP/2, databases, email.

---


<a id="term-udp-user-datagram-protocol"></a>

### 🟢 UDP (User Datagram Protocol)

Fast and simple. No connection, no guarantee of delivery or order.

💡 **Used by:** video calls, live games, DNS, streaming.

| | TCP | UDP |
|---|---|---|
| Connection | Yes (handshake) | No |
| Reliable | Yes | No |
| Ordered | Yes | No |
| Speed | Slower | Faster |
| Example | Web page, bank transfer | Video call frame |

---


<a id="term-tcp-three-way-handshake"></a>

### 🟡 TCP three-way handshake

How TCP starts a connection: `SYN → SYN-ACK → ACK`. It costs one round trip before data flows.

---


<a id="term-packet"></a>

### 🟢 Packet

A small chunk of data sent over a network. Big messages are split into packets and reassembled.

---


<a id="term-router"></a>

### 🟢 Router

A device that forwards packets between networks.

---


<a id="term-switch"></a>

### 🟡 Switch

Connects devices **inside** one network.

---


<a id="term-gateway"></a>

### 🟡 Gateway

The exit point from one network to another (your home router is the gateway to the internet).

---


<a id="term-nat-network-address-translation"></a>

### 🟡 NAT (Network Address Translation)

Lets many private devices share one public IP. Your phone and laptop at home share your router's public IP.

---


<a id="term-subnet-cidr"></a>

### 🟡 Subnet / CIDR

A smaller slice of a network. `10.0.1.0/24` means addresses `10.0.1.0` to `10.0.1.255` (256 addresses).

---


<a id="term-vpn"></a>

### 🟢 VPN

An encrypted tunnel to a private network over the internet.

---


<a id="term-dns-domain-name-system"></a>

### 🟢 DNS (Domain Name System)

The internet's phone book. Turns names (`google.com`) into IP addresses.

💡 **Flow:** browser → local cache → resolver → root → TLD (`.com`) → authoritative server → IP back to you.

| DNS record | Meaning |
|:-:|---|
| **A** | name → IPv4 |
| **AAAA** | name → IPv6 |
| **CNAME** | name → another name (alias) |
| **MX** | mail server |
| **NS** | which servers are authoritative |
| **TXT** | text (verification, SPF) |

---


<a id="term-dns-ttl"></a>

### 🟡 DNS TTL

How long an answer may be cached. A low TTL means faster changes but more lookups.

---


<a id="term-geodns"></a>

### 🟡 geoDNS

DNS that returns different IPs based on where the user is, so users reach the closest data center.

---


<a id="term-domain-name-url"></a>

### 🟢 Domain name / URL

- **Domain:** `example.com`
- **URL:** the full address `https://example.com:443/products?id=5#reviews`

```text
https://   example.com   :443   /products   ?id=5      #reviews
scheme     host          port   path         query     fragment
```

---


<a id="term-bandwidth"></a>

### 🟢 Bandwidth

The **maximum amount of data** a connection can carry per second (Mbps or Gbps). Like the **width of a highway**.

---


<a id="term-throughput"></a>

### 🟡 Throughput

The **actual amount** delivered per second. Always at or below bandwidth.

---


<a id="term-latency"></a>

### 🟢 Latency

The **time one request takes** to get a response, or one packet takes to travel. Measured in **milliseconds**. Like the **time to drive** from A to B, regardless of how wide the road is.

💡 **Example:** ping from India to a US server is about 200 ms. Within one data center it is about 0.5 ms.

---


<a id="term-bandwidth-vs-latency-vs-throughput"></a>

### 🟢 Bandwidth vs latency vs throughput

| | Meaning | Highway analogy | Unit |
|---|---|---|---|
| **Bandwidth** | Maximum capacity | Number of lanes | Mbps, Gbps |
| **Throughput** | Real delivered rate | Cars actually passing per minute | Mbps, requests/s |
| **Latency** | Delay for one trip | Time to drive the route | ms |

A satellite link can have high bandwidth but high latency.

---


<a id="term-rtt-round-trip-time"></a>

### 🟡 RTT (Round-Trip Time)

Time for a request to go and the reply to come back. Ping measures it.

---


<a id="term-jitter"></a>

### 🟡 Jitter

Variation in latency. Important for voice and video calls.

---


<a id="term-packet-loss"></a>

### 🟡 Packet loss

Packets that never arrive. TCP resends them (adds delay). UDP does not.

---


<a id="term-congestion"></a>

### 🟡 Congestion

Too much traffic for the network, causing delay and loss.

---


<a id="term-cdn-content-delivery-network"></a>

### 🟢 CDN (Content Delivery Network)

Servers around the world that cache static files near users. See [section 8](#8-caching).

---


<a id="term-proxy"></a>

### 🟢 Proxy

A middleman server.
- **Forward proxy:** sits in front of **clients** (hides the client; corporate filter, VPN).
- **Reverse proxy:** sits in front of **servers** (hides servers; Nginx, load balancing, TLS). Users do not know the real server.

---


<a id="term-firewall"></a>

### 🟢 Firewall

Allows or blocks traffic using rules (for example "allow only port 443").

---


<a id="term-anycast"></a>

### 🔴 Anycast

Many servers share the same IP and the network routes you to the nearest one. Used by DNS providers and CDNs.

---


<a id="term-bgp"></a>

### 🔴 BGP

The protocol that exchanges routes between big networks on the internet.

---


<a id="term-peer-to-peer-p2p"></a>

### 🟡 Peer-to-peer (P2P)

Computers talk to each other directly without a central server (BitTorrent).

---

[⬆ Back to contents](#-contents)

---

🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨

# 3. Web and HTTP

> 🕸️ *How browsers, servers and the web communicate.*

<details>
<summary><b>📌 Terms in this section (25)</b></summary>

🟢 Client · 🟢 Server · 🟢 Client-server model · 🟢 Web server · 🟢 Application server · 🟡 Web server vs application server · 🟢 Frontend / backend · 🟢 HTTP · 🟢 HTTPS · 🟢 HTTP methods · 🟢 HTTP status codes · 🟡 HTTP headers · 🟢 Cookie · 🟢 Session · 🟢 Stateless vs stateful · 🟡 HTTP/1.1, HTTP/2, HTTP/3 · 🟡 Keep-alive · 🟡 TLS / SSL · 🟡 WebSocket · 🟡 Long polling / Server-Sent Events · 🟡 CORS · 🟢 Redirect · 🟢 Static vs dynamic content · 🟡 SPA / SSR / SSG · 🟡 REST / GraphQL / gRPC

</details>


<a id="term-client"></a>

### 🟢 Client

The side that **asks**: a browser, mobile app, or another server.

---


<a id="term-server"></a>

### 🟢 Server

A program (or a machine) that **answers** requests.

---


<a id="term-client-server-model"></a>

### 🟢 Client-server model

Clients send requests, servers send responses.

---


<a id="term-web-server"></a>

### 🟢 Web server

Software that receives HTTP requests and returns responses. It can serve **static files** (HTML, images) or pass requests to the application.

💡 **Examples:** Nginx, Apache, IIS, Caddy.

---


<a id="term-application-server"></a>

### 🟢 Application server

Runs your **business logic** (code) and talks to the database.

💡 **Examples:** Tomcat, Gunicorn, Node.js with Express, Spring Boot.

---


<a id="term-web-server-vs-application-server"></a>

### 🟡 Web server vs application server

| | Web server | Application server |
|---|---|---|
| Job | Serve files, route, terminate TLS | Run app code |
| Content | Mostly static | Dynamic |
| Example | Nginx | Gunicorn (Python), Tomcat (Java) |

In practice they are often combined or Nginx sits in front of an app server.

---


<a id="term-frontend-backend"></a>

### 🟢 Frontend / backend

- **Frontend:** what the user sees (HTML, CSS, JavaScript, mobile UI).
- **Backend:** servers, logic, databases behind the scenes.

---


<a id="term-http-hypertext-transfer-protocol"></a>

### 🟢 HTTP (HyperText Transfer Protocol)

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

---


<a id="term-https"></a>

### 🟢 HTTPS

HTTP **inside TLS encryption**. Port 443. Protects data from being read or changed on the way.

---


<a id="term-http-methods"></a>

### 🟢 HTTP methods

| Method | Purpose | Safe | Idempotent |
|---|---|:-:|:-:|
| **GET** | Read data | ✅ | ✅ |
| **POST** | Create / run an action | ❌ | ❌ |
| **PUT** | Replace a resource | ❌ | ✅ |
| **PATCH** | Partially update | ❌ | Usually not |
| **DELETE** | Remove | ❌ | ✅ |
| **HEAD** | Headers only | ✅ | ✅ |
| **OPTIONS** | What is allowed (CORS) | ✅ | ✅ |

---


<a id="term-http-status-codes"></a>

### 🟢 HTTP status codes

| Range | Meaning | Common codes |
|:-:|---|---|
| **1xx** | Info | 101 Switching Protocols |
| **2xx** | Success | 200 OK, 201 Created, 204 No Content |
| **3xx** | Redirect | 301 Moved Permanently, 302 Found, 304 Not Modified |
| **4xx** | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 429 Too Many Requests |
| **5xx** | Server error | 500 Internal Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout |

---


<a id="term-http-headers"></a>

### 🟡 HTTP headers

Extra information with a request or response: `Content-Type`, `Authorization`, `Cache-Control`, `User-Agent`, `Cookie`.

---


<a id="term-cookie"></a>

### 🟢 Cookie

A small piece of data a server asks the browser to store and send back. Used for sessions and preferences.

---


<a id="term-session"></a>

### 🟢 Session

Data the server remembers about a user between requests (for example "logged in"). Usually identified by a **session ID** in a cookie.

---


<a id="term-stateless-vs-stateful"></a>

### 🟢 Stateless vs stateful

- **Stateless:** the server keeps nothing between requests. Any server can answer any request.
- **Stateful:** the server remembers the client between requests.

---


<a id="term-http-1-1-http-2-http-3"></a>

### 🟡 HTTP/1.1, HTTP/2, HTTP/3

| Version | Key idea |
|:-:|---|
| 1.1 | One request at a time per connection (keep-alive helps) |
| 2 | **Multiplexing**: many requests over one connection |
| 3 | Runs over **QUIC (UDP)**, faster connection setup, fewer stalls |

---


<a id="term-keep-alive"></a>

### 🟡 Keep-alive

Reuse one TCP connection for many requests, avoiding repeated handshakes.

---


<a id="term-tls-ssl"></a>

### 🟡 TLS / SSL

Encryption for connections. **SSL** is the old name. A **certificate** proves the server's identity.

---


<a id="term-websocket"></a>

### 🟡 WebSocket

A **two-way, long-lived** connection between client and server. Used for chat, live updates, games.

---


<a id="term-long-polling-server-sent-events-sse"></a>

### 🟡 Long polling / Server-Sent Events (SSE)

Ways to get server updates without WebSocket. **Long polling:** client asks and the server holds the request open until there is news. **SSE:** the server streams updates one-way.

---


<a id="term-cors-cross-origin-resource-sharing"></a>

### 🟡 CORS (Cross-Origin Resource Sharing)

Browser rule: a page from `a.com` may call `b.com` only if `b.com` allows it with headers.

---


<a id="term-redirect"></a>

### 🟢 Redirect

The server tells the client to go to another URL (301 permanent, 302 temporary).

---


<a id="term-static-vs-dynamic-content"></a>

### 🟢 Static vs dynamic content

- **Static:** same file for everyone (images, CSS, JS). Easy to cache and put on a CDN.
- **Dynamic:** built per request (your feed, your cart).

---


<a id="term-spa-ssr-ssg"></a>

### 🟡 SPA / SSR / SSG

- **SPA:** single-page app, rendered in the browser.
- **SSR:** server renders HTML for each request.
- **SSG:** pages built ahead of time.

---


<a id="term-rest-graphql-grpc"></a>

### 🟡 REST / GraphQL / gRPC

See [section 11](#11-apis-and-communication-styles).

---

[⬆ Back to contents](#-contents)

---

🟧🟧🟧🟧🟧🟧🟧🟧🟧🟧🟧🟧

# 4. Servers and infrastructure

> 🖥️ *The machines, tiers and traffic managers behind a service.*

<details>
<summary><b>📌 Terms in this section (22)</b></summary>

🟢 Server · 🟢 Data center · 🟡 Region / Availability Zone · 🟢 Node / instance / host · 🟢 Cluster · 🟢 Tier · 🟢 Load balancer · 🟡 L4 vs L7 load balancer · 🟡 Health check · 🟢 Reverse proxy · 🟡 API gateway · 🟡 Sticky session · 🟢 Failover · 🟢 Redundancy · 🟢 Single point of failure · 🟡 Hot / warm / cold standby · 🟡 Active-active vs active-passive · 🟢 Autoscaling · 🟡 Provisioning / over-provisioning · 🟡 Bare metal / VM / container / serverless · 🟡 Edge server / edge computing · 🟢 On-premises vs cloud

</details>


<a id="term-server-2"></a>

### 🟢 Server

A computer (or program) that serves others. Usually runs 24/7.

---


<a id="term-data-center"></a>

### 🟢 Data center

A building full of servers, power, cooling and networking.

---


<a id="term-region-availability-zone-az"></a>

### 🟡 Region / Availability Zone (AZ)

- **Region:** a geographic area (for example `us-east-1`).
- **AZ:** a separate data center inside a region. Spreading across AZs protects against a single building failing.

---


<a id="term-node-instance-host"></a>

### 🟢 Node / instance / host

One machine or virtual machine in a cluster.

---


<a id="term-cluster"></a>

### 🟢 Cluster

A group of machines working together as one system.

---


<a id="term-tier"></a>

### 🟢 Tier

A layer of the architecture: **web tier**, **application tier**, **data tier**, **cache tier**.

---


<a id="term-load-balancer-lb"></a>

### 🟢 Load balancer (LB)

Spreads incoming requests over several servers.

💡 **Example:** 3 web servers behind one LB. Users see a single address.

| Algorithm | Idea |
|---|---|
| Round robin | Take turns |
| Weighted round robin | Stronger servers get more |
| Least connections | Server with fewest active connections |
| IP hash | Same client IP → same server |

---


<a id="term-l4-vs-l7-load-balancer"></a>

### 🟡 L4 vs L7 load balancer

- **L4:** routes by IP and port (fast, simple).
- **L7:** understands HTTP, routes by URL or header (smarter).

---


<a id="term-health-check"></a>

### 🟡 Health check

The LB regularly asks `GET /health`. Servers that fail are removed from rotation.

---


<a id="term-reverse-proxy"></a>

### 🟢 Reverse proxy

Receives client requests and forwards them to backend servers. Can do TLS, caching, compression, load balancing.

---


<a id="term-api-gateway"></a>

### 🟡 API gateway

One front door for all APIs: authentication, rate limiting, routing, logging.

---


<a id="term-sticky-session-session-affinity"></a>

### 🟡 Sticky session (session affinity)

The LB sends the same user to the same server every time. Easy, but hurts scaling and failover.

---


<a id="term-failover"></a>

### 🟢 Failover

Automatically switching to a backup when the main component fails.

---


<a id="term-redundancy"></a>

### 🟢 Redundancy

Having extra copies of components so one failure does not stop the system.

---


<a id="term-single-point-of-failure-spof"></a>

### 🟢 Single point of failure (SPOF)

A component whose failure takes down the whole system. *Example:* one load balancer, one database, one cache server.

---


<a id="term-hot-warm-cold-standby"></a>

### 🟡 Hot / warm / cold standby

| Type | State of backup | Failover time |
|---|---|---|
| **Hot** | Running and in sync | Seconds |
| **Warm** | Running, partly ready | Minutes |
| **Cold** | Off or empty | Longest |

---


<a id="term-active-active-vs-active-passive"></a>

### 🟡 Active-active vs active-passive

- **Active-active:** all copies serve traffic.
- **Active-passive:** one serves, the other waits.

---


<a id="term-autoscaling"></a>

### 🟢 Autoscaling

Adding or removing servers automatically based on load (CPU, requests).

---


<a id="term-provisioning-over-provisioning"></a>

### 🟡 Provisioning / over-provisioning

Setting up resources. **Over-provisioning** means having more than needed as a safety buffer.

---


<a id="term-bare-metal-vm-container-serverless"></a>

### 🟡 Bare metal / VM / container / serverless

| Option | What it is |
|---|---|
| **Bare metal** | A whole physical machine |
| **VM** | A virtual computer on shared hardware |
| **Container** | Lightweight package of an app and its dependencies (Docker) |
| **Serverless** | You deploy functions, the cloud runs and scales them (AWS Lambda) |

---


<a id="term-edge-server-edge-computing"></a>

### 🟡 Edge server / edge computing

Servers close to users that run logic or cache content near them.

---


<a id="term-on-premises-vs-cloud"></a>

### 🟢 On-premises vs cloud

- **On-prem:** you own and run the hardware.
- **Cloud:** you rent (AWS, Azure, GCP).

---

[⬆ Back to contents](#-contents)

---

🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥

# 5. Performance and capacity

> ⚡ *How fast, how much, and where it slows down.*

<details>
<summary><b>📌 Terms in this section (20)</b></summary>

🟢 Latency · 🟡 Percentiles: p50, p95, p99 · 🔴 Tail latency · 🟢 Throughput · 🟡 Response time vs latency · 🟢 Load · 🟡 Concurrency · 🔴 Little's Law · 🟡 Peak vs average load · 🟢 Bottleneck · 🟡 Utilization / saturation · 🟡 Capacity planning · 🟢 Back-of-the-envelope estimation · 🟡 Benchmark / load test / stress test · 🟡 Profiling · 🟡 Throttling · 🟡 Rate limiting · 🔴 Backpressure · 🟡 Warm-up / cold start · 🟡 N+1 query problem

</details>


<a id="term-latency-2"></a>

### 🟢 Latency

Time for one operation. See [section 2](#2-networking-basics). Always think in **percentiles**, not just averages.

---


<a id="term-percentiles-p50-p95-p99"></a>

### 🟡 Percentiles: p50, p95, p99

- **p50 (median):** half of the requests are faster than this.
- **p99:** 99% of requests are faster than this, so 1% are slower.

💡 **Example:** average 100 ms can hide a p99 of 3 seconds. Slow tail requests hurt real users, so teams track p99.

---


<a id="term-tail-latency"></a>

### 🔴 Tail latency

The slowest few percent of requests (p99, p99.9). In systems that call many services, tail latency adds up.

---


<a id="term-throughput-2"></a>

### 🟢 Throughput

Work done per unit of time.
- **QPS / RPS:** queries or requests per second.
- **TPS:** transactions per second.
- **IOPS:** disk input/output operations per second.

---


<a id="term-response-time-vs-latency"></a>

### 🟡 Response time vs latency

**Response time** is what the client sees: network + queue + processing. **Latency** often means the waiting delay only. People use them loosely, so clarify when asked.

---


<a id="term-load"></a>

### 🟢 Load

How much work the system is asked to do (requests per second, users online).

---


<a id="term-concurrency-users"></a>

### 🟡 Concurrency (users)

How many requests are being handled at the same moment.

---


<a id="term-little-s-law"></a>

### 🔴 Little's Law

`concurrent requests = arrival rate × average time in system`

💡 **Example:** 1,000 req/s × 0.2 s = 200 requests in flight at once.

---


<a id="term-peak-vs-average-load"></a>

### 🟡 Peak vs average load

Traffic is uneven. Design for **peak** (often 2–10× the average).

---


<a id="term-bottleneck"></a>

### 🟢 Bottleneck

The slowest part that limits the whole system (a slow query, a single DB). Fix the bottleneck first.

---


<a id="term-utilization-saturation"></a>

### 🟡 Utilization / saturation

Utilization is how busy a resource is (CPU 70%). Saturation is work waiting because the resource is full.

---


<a id="term-capacity-planning"></a>

### 🟡 Capacity planning

Estimating how much hardware you need for future load.

---


<a id="term-back-of-the-envelope-estimation"></a>

### 🟢 Back-of-the-envelope estimation

Quick rough math to size a system. See [section 17](#17-units-numbers-and-estimation).

---


<a id="term-benchmark-load-test-stress-test"></a>

### 🟡 Benchmark / load test / stress test

- **Benchmark:** measure performance on a defined test.
- **Load test:** simulate expected traffic.
- **Stress test:** push past limits to see where it breaks.

---


<a id="term-profiling"></a>

### 🟡 Profiling

Measuring where a program spends time to find hot spots.

---


<a id="term-throttling"></a>

### 🟡 Throttling

Deliberately limiting speed or requests to protect a system.

---


<a id="term-rate-limiting"></a>

### 🟡 Rate limiting

Capping requests per user or IP (for example 100 per minute). Returns **429 Too Many Requests** when exceeded.
Common algorithms: token bucket, leaky bucket, fixed window, sliding window.

---


<a id="term-backpressure"></a>

### 🔴 Backpressure

When a consumer is overloaded, it tells producers to slow down (or the queue fills) instead of crashing.

---


<a id="term-warm-up-cold-start"></a>

### 🟡 Warm-up / cold start

A new server, cache or function is slow at first. **Cold start** is the delay of starting an idle serverless function.

---


<a id="term-n-1-query-problem"></a>

### 🟡 N+1 query problem

Making 1 query for a list, then N more queries for each item. *Example:* load 100 posts, then 100 separate queries for authors. Fix with a join or batch fetch.

---

[⬆ Back to contents](#-contents)

---

🟪🟪🟪🟪🟪🟪🟪🟪🟪🟪🟪🟪

# 6. Scalability and availability

> 📈 *Growing load and staying up when things fail.*

<details>
<summary><b>📌 Terms in this section (22)</b></summary>

🟢 Scalability · 🟢 Vertical scaling · 🟢 Horizontal scaling · 🟢 Availability · 🟡 Reliability · 🟡 Durability · 🟡 Availability vs reliability vs durability · 🟡 Fault vs failure · 🟡 Fault tolerance · 🟢 High availability · 🟡 Disaster recovery · 🟡 RTO / RPO · 🟡 SLI / SLO / SLA · 🟡 Elasticity · 🟡 Graceful degradation · 🟡 Circuit breaker · 🟡 Retry, timeout, backoff · 🔴 Bulkhead · 🟡 Cascading failure · 🟡 Thundering herd · 🟡 Blast radius · 🔴 Chaos engineering

</details>


<a id="term-scalability"></a>

### 🟢 Scalability

How well a system handles **growing** load by adding resources.

---


<a id="term-vertical-scaling-scale-up"></a>

### 🟢 Vertical scaling (scale up)

Make one machine **bigger** (more CPU, RAM). Simple, but has a ceiling and is a SPOF.

---


<a id="term-horizontal-scaling-scale-out"></a>

### 🟢 Horizontal scaling (scale out)

Add **more machines**. Needs a way to split work (load balancer, sharding).

---


<a id="term-availability"></a>

### 🟢 Availability

The percentage of time a system works. Often measured in **nines**.

| Availability | Downtime per year | Per month |
|:-:|:-:|:-:|
| 99% ("two nines") | ~3.65 days | ~7.3 hours |
| 99.9% ("three nines") | ~8.8 hours | ~43.8 min |
| 99.99% ("four nines") | ~52.6 min | ~4.4 min |
| 99.999% ("five nines") | ~5.3 min | ~26 s |

---


<a id="term-reliability"></a>

### 🟡 Reliability

The system gives **correct** results consistently and keeps working despite faults.

---


<a id="term-durability"></a>

### 🟡 Durability

Once data is stored, it is **not lost**. Storage services advertise things like "eleven nines" durability.

---


<a id="term-availability-vs-reliability-vs-durability"></a>

### 🟡 Availability vs reliability vs durability

- **Available:** can I use it right now?
- **Reliable:** does it work correctly over time?
- **Durable:** is my data still there tomorrow?

---


<a id="term-fault-vs-failure"></a>

### 🟡 Fault vs failure

A **fault** is one part misbehaving. A **failure** is the whole system not delivering. Good design tolerates faults so they do not become failures.

---


<a id="term-fault-tolerance"></a>

### 🟡 Fault tolerance

Continuing to work when parts fail.

---


<a id="term-high-availability-ha"></a>

### 🟢 High availability (HA)

Design aimed at very little downtime: redundancy, failover, no SPOFs.

---


<a id="term-disaster-recovery-dr"></a>

### 🟡 Disaster recovery (DR)

Plan to restore service after a major event (data center loss).

---


<a id="term-rto-rpo"></a>

### 🟡 RTO / RPO

- **RTO (Recovery Time Objective):** how long you can be down.
- **RPO (Recovery Point Objective):** how much data you can afford to lose, measured in time.

💡 **Example:** RPO 5 min means backups or replicas must be no more than 5 minutes behind.

---


<a id="term-sli-slo-sla"></a>

### 🟡 SLI / SLO / SLA

| Term | Meaning | Example |
|---|---|---|
| **SLI** | Measured indicator | 99.95% of requests succeeded |
| **SLO** | Target you set | 99.9% success each month |
| **SLA** | Contract with consequences | Credit if below 99.5% |

---


<a id="term-elasticity"></a>

### 🟡 Elasticity

Scaling up **and down** automatically as demand changes.

---


<a id="term-graceful-degradation"></a>

### 🟡 Graceful degradation

When something fails, the system keeps working with fewer features. *Example:* recommendations disappear but checkout still works.

---


<a id="term-circuit-breaker"></a>

### 🟡 Circuit breaker

Stops calling a failing service for a while so it can recover and failures do not spread.
States: **closed** (normal) → **open** (calls blocked) → **half-open** (test a few calls).

---


<a id="term-retry-timeout-backoff"></a>

### 🟡 Retry, timeout, backoff

- **Timeout:** stop waiting after a limit.
- **Retry:** try again.
- **Exponential backoff:** wait longer each retry (1s, 2s, 4s) to avoid overload. Add **jitter** (random delay).

---


<a id="term-bulkhead"></a>

### 🔴 Bulkhead

Isolate parts of the system (separate thread pools) so one failure cannot sink everything, like ship compartments.

---


<a id="term-cascading-failure"></a>

### 🟡 Cascading failure

One failure causes others in a chain reaction.

---


<a id="term-thundering-herd"></a>

### 🟡 Thundering herd

Many clients act at the same moment (for example after a cache expires or a server restarts) and overwhelm a service.

---


<a id="term-blast-radius"></a>

### 🟡 Blast radius

How much of the system a failure affects. Smaller is better.

---


<a id="term-chaos-engineering"></a>

### 🔴 Chaos engineering

Intentionally breaking things in a controlled way to test resilience (Netflix Chaos Monkey).

---

[⬆ Back to contents](#-contents)

---

🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦

# 7. Databases and storage

> 🗄️ *Where data lives and how it stays correct.*

<details>
<summary><b>📌 Terms in this section (40)</b></summary>

🟢 Database · 🟢 DBMS · 🟢 Relational database · 🟢 NoSQL · 🟢 Table, row, column · 🟢 Primary key · 🟢 Foreign key · 🟢 Schema · 🟡 Index · 🔴 B-tree / LSM-tree · 🟢 Query / SQL / join · 🟡 Normalization / denormalization · 🟢 Transaction · 🟡 ACID · 🔴 Isolation levels · 🟡 Locking: optimistic vs pessimistic · 🟡 Deadlock · 🟡 BASE · 🟡 CAP theorem · 🔴 PACELC · 🟡 Consistency models · 🟢 Replication · 🟡 Synchronous vs asynchronous replication · 🟡 Replication lag · 🟢 Sharding · 🟡 Shard key / partition key · 🟡 Hot spot / hot key · 🟡 Resharding · 🟡 Vertical vs horizontal partitioning · 🟡 Data warehouse / data lake · 🟡 OLTP vs OLAP · 🟡 ETL / ELT · 🟡 Storage types · 🟡 Blob · 🟡 Backup / snapshot / point-in-time recovery · 🟡 Connection pool · 🔴 Write-ahead log · 🟡 Full-text search · 🟡 Time-series database · 🔴 Bloom filter

</details>


<a id="term-database-db"></a>

### 🟢 Database (DB)

Organized, persistent storage of data with ways to query it.

---


<a id="term-dbms"></a>

### 🟢 DBMS

Software that manages a database (MySQL, PostgreSQL).

---


<a id="term-relational-database-sql-rdbms"></a>

### 🟢 Relational database (SQL / RDBMS)

Data in **tables** with rows and columns, linked by keys, queried with **SQL**.

💡 **Examples:** MySQL, PostgreSQL, Oracle, SQL Server.

---


<a id="term-nosql"></a>

### 🟢 NoSQL

"Not only SQL". Non-relational stores. Four main types:

| Type | Idea | Examples |
|---|---|---|
| **Key-value** | `key → value` | Redis, DynamoDB |
| **Document** | JSON-like documents | MongoDB, CouchDB |
| **Column-family** | Wide rows, high write volume | Cassandra, HBase |
| **Graph** | Nodes and relationships | Neo4j |

---


<a id="term-table-row-column"></a>

### 🟢 Table, row, column

Table = collection. Row = one record. Column = one attribute.

---


<a id="term-primary-key"></a>

### 🟢 Primary key

A column (or columns) that **uniquely identifies** each row (`user_id`).

---


<a id="term-foreign-key"></a>

### 🟢 Foreign key

A column that points to another table's primary key. *Example:* `orders.user_id → users.id`.

---


<a id="term-schema"></a>

### 🟢 Schema

The structure of the data: tables, columns, types.

---


<a id="term-index"></a>

### 🟡 Index

A separate structure that makes lookups **fast**, like a book's index. Speeds up reads, slows writes slightly, uses space.

💡 **Example:** without an index on `email`, finding a user scans the whole table. With it, the lookup is near-instant.

---


<a id="term-b-tree-lsm-tree"></a>

### 🔴 B-tree / LSM-tree

Two main ways databases store data on disk. **B-tree** (MySQL, PostgreSQL): good for reads. **LSM-tree** (Cassandra, RocksDB): good for heavy writes.

---


<a id="term-query-sql-join"></a>

### 🟢 Query / SQL / join

**SQL** is the language to query relational data. A **join** combines rows from tables.

```sql
SELECT u.name, o.total
FROM users u
JOIN orders o ON o.user_id = u.id
WHERE o.total > 100;
```

---


<a id="term-normalization-denormalization"></a>

### 🟡 Normalization / denormalization

- **Normalization:** split data into tables to avoid duplication.
- **Denormalization:** duplicate some data on purpose to make reads fast (avoid joins). Common after sharding.

---


<a id="term-transaction"></a>

### 🟢 Transaction

A group of operations that succeed or fail **together**. *Example:* moving money: subtract from A and add to B.

---


<a id="term-acid"></a>

### 🟡 ACID

| Letter | Meaning |
|:-:|---|
| **A**tomicity | All or nothing |
| **C**onsistency | Data rules always hold |
| **I**solation | Concurrent transactions do not interfere |
| **D**urability | Committed data survives crashes |

---


<a id="term-isolation-levels"></a>

### 🔴 Isolation levels

Read uncommitted, read committed, repeatable read, serializable. Higher level means safer but slower. Problems they prevent: **dirty read**, **non-repeatable read**, **phantom read**.

---


<a id="term-locking-optimistic-vs-pessimistic"></a>

### 🟡 Locking: optimistic vs pessimistic

- **Pessimistic:** lock the data before changing it.
- **Optimistic:** do not lock, check a version number when saving, retry if changed.

---


<a id="term-deadlock"></a>

### 🟡 Deadlock

Two transactions each wait for the other's lock forever. Databases detect and cancel one.

---


<a id="term-base"></a>

### 🟡 BASE

*Basically Available, Soft state, Eventually consistent.* The trade-off many NoSQL systems make.

---


<a id="term-cap-theorem"></a>

### 🟡 CAP theorem

In a distributed system with a **partition** (network split) you must choose between **Consistency** and **Availability**.
- **CP:** reject some requests to stay correct.
- **AP:** keep answering, possibly with stale data.

---


<a id="term-pacelc"></a>

### 🔴 PACELC

Extension of CAP: if there is a Partition choose A or C, **Else** (normal operation) choose **L**atency or **C**onsistency.

---


<a id="term-consistency-models"></a>

### 🟡 Consistency models

| Model | Meaning |
|---|---|
| **Strong** | Everyone sees the latest write immediately |
| **Eventual** | Replicas agree **after some time** |
| **Read-your-writes** | You always see your own updates |
| **Causal** | Related events are seen in order |

---


<a id="term-replication"></a>

### 🟢 Replication

Keeping **copies** of data on several servers.
- **Primary / leader / master:** takes writes.
- **Replica / follower / slave:** copies data, serves reads.

---


<a id="term-synchronous-vs-asynchronous-replication"></a>

### 🟡 Synchronous vs asynchronous replication

- **Sync:** primary waits for the replica (safe, slower).
- **Async:** primary does not wait (fast, replica may lag).

---


<a id="term-replication-lag"></a>

### 🟡 Replication lag

The delay before a replica has the latest data. A user may read **stale** data from a replica.

---


<a id="term-sharding-partitioning"></a>

### 🟢 Sharding (partitioning)

Splitting data across multiple databases so each holds **part** of it.

💡 **Example:** `user_id % 4` decides which of 4 shards stores the user.

---


<a id="term-shard-key-partition-key"></a>

### 🟡 Shard key / partition key

The field used to decide the shard. Needs to spread data evenly.

---


<a id="term-hot-spot-hot-key"></a>

### 🟡 Hot spot / hot key

A shard or key that gets far more traffic than others (a celebrity account).

---


<a id="term-resharding"></a>

### 🟡 Resharding

Moving data when the number of shards changes. **Consistent hashing** reduces the data moved.

---


<a id="term-vertical-vs-horizontal-partitioning"></a>

### 🟡 Vertical vs horizontal partitioning

- **Vertical:** split by columns or by feature (users DB, orders DB).
- **Horizontal:** split by rows (sharding).

---


<a id="term-data-warehouse-data-lake"></a>

### 🟡 Data warehouse / data lake

- **Warehouse:** structured data for analytics (BigQuery, Redshift, Snowflake).
- **Lake:** raw data of any type in cheap storage (S3).

---


<a id="term-oltp-vs-olap"></a>

### 🟡 OLTP vs OLAP

- **OLTP:** many small transactions (orders, logins).
- **OLAP:** large analytical queries (monthly revenue).

---


<a id="term-etl-elt"></a>

### 🟡 ETL / ELT

Extract, transform, load: moving data from sources into a warehouse.

---


<a id="term-storage-types"></a>

### 🟡 Storage types

| Type | Idea | Example |
|---|---|---|
| **Block** | Raw disks attached to a server | AWS EBS |
| **File** | Shared folders | NFS, EFS |
| **Object** | Files as objects with IDs and metadata, accessed by HTTP | Amazon S3 |

---


<a id="term-blob"></a>

### 🟡 Blob

Binary large object (images, videos). Store blobs in **object storage**, store their URLs in the database.

---


<a id="term-backup-snapshot-point-in-time-recovery"></a>

### 🟡 Backup / snapshot / point-in-time recovery

- **Backup:** a copy to restore from.
- **Snapshot:** state of data at one moment.
- **PITR:** restore to any chosen moment.

> Replication is **not** a backup: a mistaken delete replicates too.

---


<a id="term-connection-pool"></a>

### 🟡 Connection pool

A set of reusable database connections, since opening one is expensive.

---


<a id="term-write-ahead-log-wal"></a>

### 🔴 Write-ahead log (WAL)

Changes are written to a log first, then to data files, so the database can recover after a crash.

---


<a id="term-full-text-search"></a>

### 🟡 Full-text search

Searching words inside text, with ranking (Elasticsearch, OpenSearch, Solr). Uses an **inverted index**: `word → list of documents`.

---


<a id="term-time-series-database"></a>

### 🟡 Time-series database

Optimized for data stamped with time (metrics): InfluxDB, Prometheus, TimescaleDB.

---


<a id="term-bloom-filter"></a>

### 🔴 Bloom filter

A compact structure that says "definitely not present" or "maybe present". Used to skip pointless lookups.

---

[⬆ Back to contents](#-contents)

---

🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩

# 8. Caching

> 🚀 *Keeping answers close so they come back fast.*

<details>
<summary><b>📌 Terms in this section (15)</b></summary>

🟢 Cache · 🟢 Cache hit / miss · 🟢 TTL · 🟢 Eviction policy · 🟡 Cache-aside · 🟡 Read-through / write-through / write-back / write-around · 🟡 Cache invalidation · 🟢 Stale data · 🟡 Cache stampede / penetration / avalanche · 🟢 In-memory cache · 🟡 Distributed cache · 🟢 CDN · 🟡 Origin · 🟡 Browser cache / HTTP caching · 🟡 Memoization

</details>


<a id="term-cache"></a>

### 🟢 Cache

Fast, temporary storage of results for quick reuse.

💡 **Example:** store a user's profile in Redis for 5 minutes so the database is not hit every time.

---


<a id="term-cache-hit-miss"></a>

### 🟢 Cache hit / miss

- **Hit:** data found in cache.
- **Miss:** not found, must go to the source.
- **Hit ratio** = hits ÷ (hits + misses).

---


<a id="term-ttl-time-to-live"></a>

### 🟢 TTL (Time to Live)

How long a cached item is valid before it expires.

---


<a id="term-eviction-policy"></a>

### 🟢 Eviction policy

What to remove when the cache is full: **LRU** (least recently used), **LFU** (least frequently used), **FIFO**.

---


<a id="term-cache-aside-lazy-loading"></a>

### 🟡 Cache-aside (lazy loading)

App checks the cache. On a miss, it reads the DB and fills the cache.

---


<a id="term-read-through-write-through-write-back-write-around"></a>

### 🟡 Read-through / write-through / write-back / write-around

| Strategy | In one line |
|---|---|
| **Read-through** | The cache itself loads data on a miss |
| **Write-through** | Write to cache **and** DB together |
| **Write-back** | Write to cache, DB later (fast, risk of loss) |
| **Write-around** | Write to DB only, skip cache |

---


<a id="term-cache-invalidation"></a>

### 🟡 Cache invalidation

Removing or updating cached data when the source changes. Notoriously hard.

---


<a id="term-stale-data"></a>

### 🟢 Stale data

Cached data that no longer matches the source.

---


<a id="term-cache-stampede-penetration-avalanche"></a>

### 🟡 Cache stampede / penetration / avalanche

| Problem | Cause |
|---|---|
| **Stampede** | A hot key expires and many requests hit the DB at once |
| **Penetration** | Requests for non-existent keys always miss |
| **Avalanche** | Many keys expire together or the cache dies |

---


<a id="term-in-memory-cache"></a>

### 🟢 In-memory cache

Cache in RAM: Redis, Memcached.

---


<a id="term-distributed-cache"></a>

### 🟡 Distributed cache

A cache spread over several servers.

---


<a id="term-cdn"></a>

### 🟢 CDN

Cache of static files at **edge** locations near users.

---


<a id="term-origin"></a>

### 🟡 Origin

The real source server behind a CDN or cache.

---


<a id="term-browser-cache-http-caching"></a>

### 🟡 Browser cache / HTTP caching

The browser stores files per `Cache-Control` and `ETag` headers. `304 Not Modified` means "your copy is still fine".

---


<a id="term-memoization"></a>

### 🟡 Memoization

Caching a function's result for given inputs inside a program.

---

[⬆ Back to contents](#-contents)

---

🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨

# 9. Distributed systems

> 🔗 *Many machines acting as one system.*

<details>
<summary><b>📌 Terms in this section (24)</b></summary>

🟢 Distributed system · 🟢 Node / peer · 🟡 Network partition · 🔴 Consensus · 🟡 Leader election · 🟡 Quorum · 🟡 Split brain · 🟢 Eventual consistency · 🟡 Strong consistency · 🟡 Idempotency · 🟡 Exactly-once / at-least-once / at-most-once · 🔴 Two-phase commit · 🔴 Saga pattern · 🟡 Consistent hashing · 🔴 Gossip protocol · 🟡 Heartbeat · 🔴 Clock skew / logical clocks · 🔴 Vector clock / CRDT · 🟡 Replication topologies · 🟡 Data locality · 🟡 Fan-out / fan-in · 🟡 Service discovery · 🔴 Sidecar / service mesh · 🔴 Orchestration vs choreography

</details>


<a id="term-distributed-system"></a>

### 🟢 Distributed system

Many computers working together that appear as **one** system to users.

---


<a id="term-node-peer"></a>

### 🟢 Node / peer

One participant machine.

---


<a id="term-network-partition"></a>

### 🟡 Network partition

The network splits so groups of nodes cannot talk to each other.

---


<a id="term-consensus"></a>

### 🔴 Consensus

Several nodes agree on one value even if some fail. Algorithms: **Paxos**, **Raft**. Used in etcd, ZooKeeper, Consul.

---


<a id="term-leader-election"></a>

### 🟡 Leader election

Choosing one node to coordinate (for example the DB primary).

---


<a id="term-quorum"></a>

### 🟡 Quorum

The minimum number of nodes that must agree. For N replicas a common rule is `W + R > N` (write count + read count) so reads overlap writes.

💡 **Example:** N=3, W=2, R=2 → strong consistency.

---


<a id="term-split-brain"></a>

### 🟡 Split brain

Two parts of a cluster both believe they are the leader. Causes conflicting writes. Prevented with quorum and fencing.

---


<a id="term-eventual-consistency"></a>

### 🟢 Eventual consistency

If no new writes occur, all replicas **eventually** show the same data.

---


<a id="term-strong-consistency"></a>

### 🟡 Strong consistency

After a write, every read sees it.

---


<a id="term-idempotency"></a>

### 🟡 Idempotency

Doing an operation many times has the same effect as once.

💡 **Example:** "set balance to 100" is idempotent. "add 10" is not. A payment API uses an **idempotency key** so a retried request does not charge twice.

---


<a id="term-exactly-once-at-least-once-at-most-once"></a>

### 🟡 Exactly-once / at-least-once / at-most-once

- **At-most-once:** may lose messages.
- **At-least-once:** may duplicate messages (most common; make consumers idempotent).
- **Exactly-once:** one effect only, difficult.

---


<a id="term-two-phase-commit-2pc"></a>

### 🔴 Two-phase commit (2PC)

A protocol for a transaction across several databases: first all vote "prepare", then all commit. Safe but slow and blocking.

---


<a id="term-saga-pattern"></a>

### 🔴 Saga pattern

A long transaction broken into steps, each with a **compensating action** to undo it if a later step fails.

💡 **Example:** book flight → book hotel → payment fails → cancel hotel → cancel flight.

---


<a id="term-consistent-hashing"></a>

### 🟡 Consistent hashing

Places servers and keys on a **ring**. Adding or removing a server moves only a small fraction of keys. Used for caches and sharding.

---


<a id="term-gossip-protocol"></a>

### 🔴 Gossip protocol

Nodes randomly share information with neighbours until everyone knows (Cassandra, Consul).

---


<a id="term-heartbeat"></a>

### 🟡 Heartbeat

A regular "I'm alive" signal used to detect failures.

---


<a id="term-clock-skew-logical-clocks"></a>

### 🔴 Clock skew / logical clocks

Computer clocks differ. Distributed systems often use **logical clocks** (Lamport, vector clocks) to order events, not wall-clock time.

---


<a id="term-vector-clock-crdt"></a>

### 🔴 Vector clock / CRDT

Tools to track causality and merge concurrent updates without conflicts (collaborative editing).

---


<a id="term-replication-topologies"></a>

### 🟡 Replication topologies

Single-leader, multi-leader, leaderless.

---


<a id="term-data-locality"></a>

### 🟡 Data locality

Keep computation close to the data to avoid slow network transfers.

---


<a id="term-fan-out-fan-in"></a>

### 🟡 Fan-out / fan-in

- **Fan-out:** one request or event triggers many.
- **Fan-in:** many results are combined into one.

💡 **Example:** posting a tweet fans out to followers' timelines.

---


<a id="term-service-discovery"></a>

### 🟡 Service discovery

How services find each other's addresses automatically (Consul, Kubernetes DNS).

---


<a id="term-sidecar-service-mesh"></a>

### 🔴 Sidecar / service mesh

A helper container next to each service that handles networking, retries, security (Istio, Linkerd).

---


<a id="term-orchestration-vs-choreography"></a>

### 🔴 Orchestration vs choreography

- **Orchestration:** one coordinator tells services what to do.
- **Choreography:** services react to events on their own.

---

[⬆ Back to contents](#-contents)

---

🟧🟧🟧🟧🟧🟧🟧🟧🟧🟧🟧🟧

# 10. Messaging and async processing

> 📨 *Work that happens later, through queues and events.*

<details>
<summary><b>📌 Terms in this section (17)</b></summary>

🟢 Synchronous vs asynchronous · 🟢 Message queue · 🟢 Producer / consumer · 🟡 Broker · 🟡 Topic / pub-sub · 🟡 Partition / consumer group · 🟡 Acknowledgement · 🟡 Dead-letter queue · 🟢 Event · 🟡 Event-driven architecture · 🔴 Event sourcing · 🔴 CQRS · 🟡 Stream processing vs batch processing · 🟡 Webhook · 🟢 Cron job / scheduler · 🟢 Worker / background job · 🟡 Throughput vs ordering trade-off

</details>


<a id="term-synchronous-vs-asynchronous"></a>

### 🟢 Synchronous vs asynchronous

- **Sync:** caller waits for the answer.
- **Async:** caller continues and gets the result later.

---


<a id="term-message-queue"></a>

### 🟢 Message queue

A buffer that holds messages between **producers** and **consumers**.

💡 **Example:** web server puts "resize photo 42" into the queue, a worker picks it up later.

---


<a id="term-producer-consumer"></a>

### 🟢 Producer / consumer

- **Producer (publisher):** creates messages.
- **Consumer (subscriber):** processes messages.

---


<a id="term-broker"></a>

### 🟡 Broker

The server that stores and delivers messages (RabbitMQ, Kafka, SQS).

---


<a id="term-topic-pub-sub"></a>

### 🟡 Topic / pub-sub

**Publish/subscribe:** a message published to a **topic** goes to **every** subscriber. A plain queue delivers each message to **one** consumer.

---


<a id="term-partition-consumer-group"></a>

### 🟡 Partition / consumer group

Kafka splits a topic into **partitions**. A **consumer group** shares the partitions so each message is handled once per group. Order is guaranteed **within** a partition.

---


<a id="term-acknowledgement-ack"></a>

### 🟡 Acknowledgement (ack)

A consumer confirms it finished. No ack means the message is redelivered.

---


<a id="term-dead-letter-queue-dlq"></a>

### 🟡 Dead-letter queue (DLQ)

Where messages go after too many failed attempts, so you can inspect them.

---


<a id="term-event"></a>

### 🟢 Event

A fact that happened ("OrderPlaced"). Events are usually immutable.

---


<a id="term-event-driven-architecture"></a>

### 🟡 Event-driven architecture

Services communicate by publishing and reacting to events.

---


<a id="term-event-sourcing"></a>

### 🔴 Event sourcing

Store the **sequence of events** as the truth, and rebuild current state from them.

---


<a id="term-cqrs"></a>

### 🔴 CQRS

Separate models for **writing** (commands) and **reading** (queries).

---


<a id="term-stream-processing-vs-batch-processing"></a>

### 🟡 Stream processing vs batch processing

- **Batch:** process big chunks on a schedule (nightly report).
- **Stream:** process data continuously as it arrives (fraud detection).

---


<a id="term-webhook"></a>

### 🟡 Webhook

A callback: a service sends an HTTP request to **your** URL when something happens (payment succeeded).

---


<a id="term-cron-job-scheduler"></a>

### 🟢 Cron job / scheduler

A task that runs at set times.

---


<a id="term-worker-background-job"></a>

### 🟢 Worker / background job

A process that handles tasks from a queue.

---


<a id="term-throughput-vs-ordering-trade-off"></a>

### 🟡 Throughput vs ordering trade-off

Strict ordering limits parallelism. Many systems order only **within a key**.

---

[⬆ Back to contents](#-contents)

---

🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥

# 11. APIs and communication styles

> 🔌 *How programs and clients talk to services.*

<details>
<summary><b>📌 Terms in this section (13)</b></summary>

🟢 REST · 🟡 RPC / gRPC · 🟡 GraphQL · 🟡 SOAP · 🟢 Endpoint · 🟢 Payload · 🟡 API versioning · 🟡 Pagination · 🟡 Rate limit headers · 🟡 Idempotency key · 🟡 Long polling / WebSocket / SSE / push notification · 🟢 SDK · 🟡 OpenAPI / Swagger

</details>


<a id="term-rest"></a>

### 🟢 REST

Architecture style using HTTP and **resources**: `GET /users/12`, `POST /users`, `DELETE /users/12`. Usually JSON, stateless.

---


<a id="term-rpc-grpc"></a>

### 🟡 RPC / gRPC

**RPC:** call a function on another machine as if it were local. **gRPC:** a fast RPC framework using HTTP/2 and protobuf, popular between internal services.

---


<a id="term-graphql"></a>

### 🟡 GraphQL

Clients ask for **exactly** the fields they need in one request. Avoids over-fetching.

---


<a id="term-soap"></a>

### 🟡 SOAP

Older XML-based API style.

---


<a id="term-endpoint"></a>

### 🟢 Endpoint

A URL where an API accepts requests (`/api/v1/orders`).

---


<a id="term-payload"></a>

### 🟢 Payload

The data carried in a request or response body.

---


<a id="term-api-versioning"></a>

### 🟡 API versioning

Keeping old clients working: `/v1/users`, `/v2/users`.

---


<a id="term-pagination"></a>

### 🟡 Pagination

Returning data in pages.
- **Offset:** `?page=3&limit=20` (simple, slow for big offsets).
- **Cursor:** `?after=abc123` (stable and fast).

---


<a id="term-rate-limit-headers"></a>

### 🟡 Rate limit headers

`X-RateLimit-Remaining`, `Retry-After`.

---


<a id="term-idempotency-key"></a>

### 🟡 Idempotency key

A unique ID the client sends so repeated requests are treated as one.

---


<a id="term-long-polling-websocket-sse-push-notification"></a>

### 🟡 Long polling / WebSocket / SSE / push notification

Ways to get updates from the server. See [section 3](#3-web-and-http).

---


<a id="term-sdk"></a>

### 🟢 SDK

Library that makes calling an API easier.

---


<a id="term-openapi-swagger"></a>

### 🟡 OpenAPI / Swagger

A standard to describe REST APIs.

---

[⬆ Back to contents](#-contents)

---

🟪🟪🟪🟪🟪🟪🟪🟪🟪🟪🟪🟪

# 12. Security

> 🔐 *Who you are, what you may do, and keeping data safe.*

<details>
<summary><b>📌 Terms in this section (19)</b></summary>

🟢 Authentication · 🟢 Authorization · 🟢 Encryption · 🟡 Symmetric vs asymmetric encryption · 🟡 Hashing vs encryption · 🟡 Salt · 🟡 Certificate / CA · 🟡 OAuth 2.0 / OpenID Connect · 🟡 JWT · 🟢 API key · 🟡 SSO · 🟢 MFA / 2FA · 🟡 RBAC / ABAC · 🟡 Least privilege · 🟡 Common attacks · 🟢 Input validation / sanitization · 🟡 Secrets management · 🟡 WAF · 🔴 Zero trust

</details>


<a id="term-authentication-authn"></a>

### 🟢 Authentication (AuthN)

**Who are you?** Proving identity (password, fingerprint, token).

---


<a id="term-authorization-authz"></a>

### 🟢 Authorization (AuthZ)

**What can you do?** Permissions after identity is known.

💡 **Example:** you log in (authentication), but only admins can delete users (authorization).

---


<a id="term-encryption"></a>

### 🟢 Encryption

Scrambling data so only holders of a key can read it.
- **At rest:** stored data encrypted (disk, DB).
- **In transit:** data encrypted while travelling (TLS).

---


<a id="term-symmetric-vs-asymmetric-encryption"></a>

### 🟡 Symmetric vs asymmetric encryption

- **Symmetric:** one shared key (AES). Fast.
- **Asymmetric:** public key + private key (RSA). Used for key exchange and signatures.

---


<a id="term-hashing-vs-encryption"></a>

### 🟡 Hashing vs encryption

Encryption can be **reversed** with a key. Hashing is **one-way**. Passwords are **hashed** (with salt), never stored in clear.

---


<a id="term-salt"></a>

### 🟡 Salt

Random data added before hashing a password so equal passwords get different hashes.

---


<a id="term-certificate-ca"></a>

### 🟡 Certificate / CA

A digital ID for a website, signed by a **Certificate Authority**, enabling HTTPS.

---


<a id="term-oauth-2-0-openid-connect"></a>

### 🟡 OAuth 2.0 / OpenID Connect

Standards for **delegated login**: "Sign in with Google" without sharing your password.

---


<a id="term-jwt-json-web-token"></a>

### 🟡 JWT (JSON Web Token)

A signed token that carries user claims. The server verifies the signature without a lookup. Hard to revoke before expiry.

---


<a id="term-api-key"></a>

### 🟢 API key

A secret string identifying the calling app.

---


<a id="term-sso-single-sign-on"></a>

### 🟡 SSO (Single Sign-On)

Log in once, access many apps.

---


<a id="term-mfa-2fa"></a>

### 🟢 MFA / 2FA

Multi-factor: password plus a second proof (code from phone).

---


<a id="term-rbac-abac"></a>

### 🟡 RBAC / ABAC

Access based on **roles** (admin, editor) or on **attributes** (department, location).

---


<a id="term-least-privilege"></a>

### 🟡 Least privilege

Give only the minimum access needed.

---


<a id="term-common-attacks"></a>

### 🟡 Common attacks

| Attack | What it is | Defense |
|---|---|---|
| **SQL injection** | Malicious SQL in input | Parameterized queries |
| **XSS** | Injecting scripts into pages | Escape output, CSP |
| **CSRF** | Tricking a logged-in user's browser into an action | CSRF tokens, SameSite cookies |
| **DDoS** | Flood a service with traffic | CDN, rate limits, scrubbing |
| **Man-in-the-middle** | Intercepting traffic | TLS |
| **Brute force** | Guessing passwords | Rate limiting, lockout, MFA |

---


<a id="term-input-validation-sanitization"></a>

### 🟢 Input validation / sanitization

Never trust user input. Check and clean it.

---


<a id="term-secrets-management"></a>

### 🟡 Secrets management

Store passwords and keys in a vault (not in code): HashiCorp Vault, AWS Secrets Manager.

---


<a id="term-waf-web-application-firewall"></a>

### 🟡 WAF (Web Application Firewall)

Filters malicious HTTP traffic.

---


<a id="term-zero-trust"></a>

### 🔴 Zero trust

Do not trust any request just because it is inside the network. Verify every request.

---

[⬆ Back to contents](#-contents)

---

🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦

# 13. Cloud, containers and DevOps

> ☁️ *Cloud, containers and shipping software.*

<details>
<summary><b>📌 Terms in this section (17)</b></summary>

🟢 Cloud computing · 🟢 Virtual machine · 🟢 Container · 🟢 Docker · 🟡 Kubernetes · 🟡 Serverless / FaaS · 🟡 Infrastructure as Code · 🟢 CI / CD · 🟡 Deployment strategies · 🟢 Rollback · 🟢 Environment: dev, staging, production · 🟡 DevOps / SRE · 🟡 Multi-tenancy · 🟡 Object storage / S3 · 🟡 VPC · 🟢 Managed service · 🟡 Vendor lock-in

</details>


<a id="term-cloud-computing"></a>

### 🟢 Cloud computing

Renting computing resources over the internet: IaaS, PaaS, SaaS.

| Model | You manage | Example |
|---|---|---|
| **IaaS** | OS and up | AWS EC2 |
| **PaaS** | Your code | Heroku, Elastic Beanstalk |
| **SaaS** | Nothing, just use it | Gmail, Slack |

---


<a id="term-virtual-machine-vm"></a>

### 🟢 Virtual machine (VM)

A software computer running on a physical machine.

---


<a id="term-container"></a>

### 🟢 Container

A lightweight, isolated package with an app and its dependencies. Starts in seconds, shares the host kernel.

---


<a id="term-docker"></a>

### 🟢 Docker

The most common container tool. An **image** is the blueprint, a **container** is a running copy.

---


<a id="term-kubernetes-k8s"></a>

### 🟡 Kubernetes (K8s)

System that runs and manages many containers: scheduling, scaling, healing.
Key terms: **pod** (smallest unit), **deployment**, **service**, **node**, **cluster**.

---


<a id="term-serverless-faas"></a>

### 🟡 Serverless / FaaS

Run functions on demand without managing servers (AWS Lambda). Pay per execution.

---


<a id="term-infrastructure-as-code-iac"></a>

### 🟡 Infrastructure as Code (IaC)

Define servers and networks in code (Terraform, CloudFormation) so they are repeatable.

---


<a id="term-ci-cd"></a>

### 🟢 CI / CD

- **CI (Continuous Integration):** build and test every change automatically.
- **CD (Continuous Delivery/Deployment):** release automatically.

---


<a id="term-deployment-strategies"></a>

### 🟡 Deployment strategies

| Strategy | How it works |
|---|---|
| **Rolling** | Replace servers a few at a time |
| **Blue-green** | Run old (blue) and new (green) side by side, switch traffic |
| **Canary** | Send a small share of users to the new version first |
| **Feature flag** | Turn features on and off without deploying |

---


<a id="term-rollback"></a>

### 🟢 Rollback

Return to the previous version after a bad release.

---


<a id="term-environment-dev-staging-production"></a>

### 🟢 Environment: dev, staging, production

Where code runs: development, a production-like test (staging), and the live system.

---


<a id="term-devops-sre"></a>

### 🟡 DevOps / SRE

- **DevOps:** culture and practices joining development and operations.
- **SRE (Site Reliability Engineering):** applying software engineering to keep systems reliable.

---


<a id="term-multi-tenancy"></a>

### 🟡 Multi-tenancy

One system serves many customers (tenants) with their data kept separate.

---


<a id="term-object-storage-s3"></a>

### 🟡 Object storage / S3

Cheap, durable storage for files accessed by HTTP.

---


<a id="term-vpc"></a>

### 🟡 VPC

Virtual Private Cloud: your own isolated network inside a cloud provider.

---


<a id="term-managed-service"></a>

### 🟢 Managed service

A cloud-run version of a tool (RDS for databases) so you do not operate it yourself.

---


<a id="term-vendor-lock-in"></a>

### 🟡 Vendor lock-in

Becoming dependent on one provider's special features.

---

[⬆ Back to contents](#-contents)

---

🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩

# 14. Observability and reliability

> 🔭 *Seeing inside a running system.*

<details>
<summary><b>📌 Terms in this section (15)</b></summary>

🟡 Observability · 🟢 Logging · 🟢 Log levels · 🟢 Metrics · 🟡 Tracing / distributed tracing · 🟡 Monitoring vs observability · 🟡 Golden signals · 🔴 RED and USE methods · 🟢 Alert / on-call / pager · 🟢 Dashboard · 🟢 Health check / heartbeat · 🟡 Incident / postmortem · 🟡 MTTR / MTBF · 🔴 Error budget · 🟡 Runbook

</details>


<a id="term-observability"></a>

### 🟡 Observability

Understanding what is happening inside a system from its outputs: **logs, metrics, traces**.

---


<a id="term-logging"></a>

### 🟢 Logging

Recording events (`2026-12-12 10:01 ERROR payment failed user=42`). Use **structured logs** (JSON) and **centralize** them.

---


<a id="term-log-levels"></a>

### 🟢 Log levels

DEBUG < INFO < WARN < ERROR < FATAL.

---


<a id="term-metrics"></a>

### 🟢 Metrics

Numbers over time: CPU %, request count, error rate.

---


<a id="term-tracing-distributed-tracing"></a>

### 🟡 Tracing / distributed tracing

Following one request across many services, with timing per step. Each request carries a **trace ID**.

---


<a id="term-monitoring-vs-observability"></a>

### 🟡 Monitoring vs observability

Monitoring watches for **known** problems. Observability helps you investigate **unknown** ones.

---


<a id="term-golden-signals"></a>

### 🟡 Golden signals

**Latency, traffic, errors, saturation.**

---


<a id="term-red-and-use-methods"></a>

### 🔴 RED and USE methods

- **RED** (for services): Rate, Errors, Duration.
- **USE** (for resources): Utilization, Saturation, Errors.

---


<a id="term-alert-on-call-pager"></a>

### 🟢 Alert / on-call / pager

An automatic notification to the engineer on duty when something breaks.

---


<a id="term-dashboard"></a>

### 🟢 Dashboard

A screen of charts for system health (Grafana).

---


<a id="term-health-check-heartbeat"></a>

### 🟢 Health check / heartbeat

A simple endpoint or signal showing that a service is alive.

---


<a id="term-incident-postmortem"></a>

### 🟡 Incident / postmortem

An **incident** is an outage. A **postmortem** is a blameless write-up of what happened, why, and how to prevent it.

---


<a id="term-mttr-mtbf"></a>

### 🟡 MTTR / MTBF

- **MTTR:** mean time to recover (shorter is better).
- **MTBF:** mean time between failures (longer is better).

---


<a id="term-error-budget"></a>

### 🔴 Error budget

The amount of failure allowed by the SLO (99.9% availability allows about 43 minutes down per month). Spend it on shipping, stop shipping when it is used up.

---


<a id="term-runbook"></a>

### 🟡 Runbook

Step-by-step instructions for handling a known problem.

---

[⬆ Back to contents](#-contents)

---

🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨

# 15. Architecture patterns

> 🏛️ *Ways to structure a whole system.*

<details>
<summary><b>📌 Terms in this section (18)</b></summary>

🟢 Monolith · 🟡 Microservices · 🟡 Service-oriented architecture · 🟢 Layered architecture · 🟢 Three-tier architecture · 🟡 Event-driven architecture · 🟡 Serverless architecture · 🔴 Hexagonal / clean architecture · 🟢 MVC · 🟡 Pub-sub / observer · 🔴 Strangler fig pattern · 🔴 Backend for Frontend · 🔴 Sidecar, ambassador, adapter · 🟡 Master-slave / leader-follower · 🟡 Shared-nothing · 🔴 Idempotent consumer / outbox pattern · 🔴 Twelve-factor app · 🔴 Domain-driven design

</details>


<a id="term-monolith"></a>

### 🟢 Monolith

The whole application as **one deployable unit**. Simple to start.

---


<a id="term-microservices"></a>

### 🟡 Microservices

Many small, independently deployable services, each owning its data.

| | Monolith | Microservices |
|---|---|---|
| Deploy | All at once | Each separately |
| Scaling | Whole app | Per service |
| Complexity | Low | High (network, tracing, versioning) |
| Best for | Small teams, early stage | Large teams, large scale |

---


<a id="term-service-oriented-architecture-soa"></a>

### 🟡 Service-oriented architecture (SOA)

Older idea of reusable services; microservices are a finer-grained version.

---


<a id="term-layered-n-tier-architecture"></a>

### 🟢 Layered (n-tier) architecture

Presentation → business logic → data layers.

---


<a id="term-three-tier-architecture"></a>

### 🟢 Three-tier architecture

Web tier, application tier, data tier.

---


<a id="term-event-driven-architecture-2"></a>

### 🟡 Event-driven architecture

Services react to events.

---


<a id="term-serverless-architecture"></a>

### 🟡 Serverless architecture

Built on managed functions and services.

---


<a id="term-hexagonal-clean-architecture"></a>

### 🔴 Hexagonal / clean architecture

Business logic at the center, independent of frameworks and databases.

---


<a id="term-mvc"></a>

### 🟢 MVC

Model-View-Controller: separate data, UI and control logic.

---


<a id="term-pub-sub-observer"></a>

### 🟡 Pub-sub / observer

Publishers announce, subscribers listen.

---


<a id="term-strangler-fig-pattern"></a>

### 🔴 Strangler fig pattern

Replace a legacy system piece by piece behind a facade.

---


<a id="term-backend-for-frontend-bff"></a>

### 🔴 Backend for Frontend (BFF)

A separate backend per client type (mobile, web) tailored to its needs.

---


<a id="term-sidecar-ambassador-adapter"></a>

### 🔴 Sidecar, ambassador, adapter

Helper-container patterns used in microservices.

---


<a id="term-master-slave-leader-follower"></a>

### 🟡 Master-slave / leader-follower

One node leads, others follow.

---


<a id="term-shared-nothing"></a>

### 🟡 Shared-nothing

Nodes do not share memory or disks, so scaling is easy.

---


<a id="term-idempotent-consumer-outbox-pattern"></a>

### 🔴 Idempotent consumer / outbox pattern

Techniques to publish events reliably alongside a database write.

---


<a id="term-twelve-factor-app"></a>

### 🔴 Twelve-factor app

Guidelines for cloud apps (config in environment, stateless processes, logs as streams).

---


<a id="term-domain-driven-design-ddd"></a>

### 🔴 Domain-driven design (DDD)

Model software around the business domain with bounded contexts.

---

[⬆ Back to contents](#-contents)

---

🟧🟧🟧🟧🟧🟧🟧🟧🟧🟧🟧🟧

# 16. Algorithms and data structures used in design

> 🧮 *Classic building blocks used in designs.*

<details>
<summary><b>📌 Terms in this section (17)</b></summary>

🟢 Hash table · 🟢 Linked list / queue / stack · 🟡 Heap / priority queue · 🟡 Tree / B-tree / trie · 🟡 Graph · 🟢 Big-O notation · 🟡 Consistent hashing · 🟡 LRU cache · 🔴 Bloom filter · 🔴 HyperLogLog · 🔴 Count-min sketch · 🟡 Rate limiting algorithms · 🟡 Load balancing algorithms · 🟡 Unique ID generation · 🔴 Geohash / quadtree · 🔴 Merkle tree · 🟢 Sorting and searching

</details>


<a id="term-hash-table-dictionary"></a>

### 🟢 Hash table (dictionary)

Key → value with O(1) average lookup.

---


<a id="term-linked-list-queue-stack"></a>

### 🟢 Linked list / queue / stack

Basic structures. Queue is FIFO, stack is LIFO.

---


<a id="term-heap-priority-queue"></a>

### 🟡 Heap / priority queue

Always gives the smallest or largest item first. Used for scheduling and top-K.

---


<a id="term-tree-b-tree-trie"></a>

### 🟡 Tree / B-tree / trie

- **Tree:** hierarchy.
- **B-tree:** database indexes.
- **Trie:** prefix tree for autocomplete.

---


<a id="term-graph"></a>

### 🟡 Graph

Nodes and edges (friends network, road map).

---


<a id="term-big-o-notation"></a>

### 🟢 Big-O notation

How cost grows with input size: O(1), O(log n), O(n), O(n log n), O(n²).

---


<a id="term-consistent-hashing-2"></a>

### 🟡 Consistent hashing

See [section 9](#9-distributed-systems).

---


<a id="term-lru-cache"></a>

### 🟡 LRU cache

Evicts the least recently used item. Built from a hash map + doubly linked list for O(1) operations.

---


<a id="term-bloom-filter-2"></a>

### 🔴 Bloom filter

See [section 7](#7-databases-and-storage).

---


<a id="term-hyperloglog"></a>

### 🔴 HyperLogLog

Estimates the number of **distinct** items using tiny memory (unique visitors).

---


<a id="term-count-min-sketch"></a>

### 🔴 Count-min sketch

Approximate frequency counting for huge streams.

---


<a id="term-rate-limiting-algorithms"></a>

### 🟡 Rate limiting algorithms

| Algorithm | Idea |
|---|---|
| **Token bucket** | Tokens refill over time. A request spends a token. Allows bursts. |
| **Leaky bucket** | Requests leave at a constant rate. Smooths traffic. |
| **Fixed window** | Count per time window. Edge bursts possible. |
| **Sliding window** | Smoother window counting. |

---


<a id="term-load-balancing-algorithms"></a>

### 🟡 Load balancing algorithms

Round robin, least connections, IP hash, consistent hashing.

---


<a id="term-unique-id-generation"></a>

### 🟡 Unique ID generation

UUID, database auto-increment, **Snowflake IDs** (time + machine + sequence).

---


<a id="term-geohash-quadtree"></a>

### 🔴 Geohash / quadtree

Ways to index locations for "nearby" searches.

---


<a id="term-merkle-tree"></a>

### 🔴 Merkle tree

Tree of hashes to quickly find differences between two copies of data.

---


<a id="term-sorting-and-searching"></a>

### 🟢 Sorting and searching

Binary search O(log n). Merge sort O(n log n).

---

[⬆ Back to contents](#-contents)

---

🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥

# 17. Units, numbers and estimation

> 📏 *Sizes, times and quick estimation math.*

<details>
<summary><b>📌 Terms in this section (8)</b></summary>

🟢 Data size units · 🟢 Time units · 🟡 Latency numbers worth remembering · 🟢 Seconds in common periods · 🟡 Estimation formulas · 🟡 Read/write ratio · 🟢 DAU / MAU · 🟡 Rule of thumb for availability math

</details>


<a id="term-data-size-units-powers-of-two"></a>

### 🟢 Data size units (powers of two)

| Unit | Approx. size | Exact power |
|---|---|---|
| 1 KB (kilobyte) | thousand bytes | 2^10 = 1,024 |
| 1 MB (megabyte) | million bytes | 2^20 |
| 1 GB (gigabyte) | billion bytes | 2^30 |
| 1 TB (terabyte) | trillion bytes | 2^40 |
| 1 PB (petabyte) | quadrillion bytes | 2^50 |

A **byte** = 8 **bits**. Bandwidth is usually in **bits** per second (Mbps), file sizes in **bytes** (MB). 100 Mbps ≈ 12.5 MB/s.

---


<a id="term-time-units"></a>

### 🟢 Time units

| Unit | Seconds |
|---|---|
| 1 millisecond (ms) | 10⁻³ |
| 1 microsecond (µs) | 10⁻⁶ |
| 1 nanosecond (ns) | 10⁻⁹ |

---


<a id="term-latency-numbers-worth-remembering-approximate"></a>

### 🟡 Latency numbers worth remembering (approximate)

| Operation | Time |
|---|---|
| CPU cache access | ~1 ns |
| Main memory read | ~100 ns |
| SSD random read | ~100 µs |
| Network round trip in the same data center | ~0.5 ms |
| Disk seek (HDD) | ~10 ms |
| Round trip California → Netherlands | ~150 ms |

Takeaways: **memory is fast, disk is slow**, **avoid cross-region calls when you can**, **compress before sending**.

---


<a id="term-seconds-in-common-periods"></a>

### 🟢 Seconds in common periods

| Period | Seconds |
|---|---|
| 1 day | 86,400 (round to ~100,000) |
| 1 month | ~2.6 million |
| 1 year | ~31.5 million |

---


<a id="term-estimation-formulas"></a>

### 🟡 Estimation formulas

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

---


<a id="term-read-write-ratio"></a>

### 🟡 Read/write ratio

How many reads for each write. Social feeds are read-heavy (100:1). Logging systems are write-heavy.

---


<a id="term-dau-mau"></a>

### 🟢 DAU / MAU

Daily / monthly **active users**.

---


<a id="term-rule-of-thumb-for-availability-math"></a>

### 🟡 Rule of thumb for availability math

Components **in series** multiply their availability (two 99.9% parts give ~99.8%). Components **in parallel** (redundant) improve it.

---

[⬆ Back to contents](#-contents)

---

🟪🟪🟪🟪🟪🟪🟪🟪🟪🟪🟪🟪

# 18. Quick comparison tables

> ⚖️ *Side-by-side comparisons.*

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

[⬆ Back to contents](#-contents)

---

🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦🟦

# 19. One request, end to end

> 🔄 *The whole journey of one web request.*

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

[⬆ Back to contents](#-contents)

---

🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩

# 20. A to Z index

> 🔤 *Click a letter to open it, then click a term to jump straight to it. `§n` is the section number from the contents table.*

<details>
<summary><b>A</b> &nbsp;·&nbsp; 15 terms</summary>

- [ACID](#term-acid) &nbsp; `§7`
- [Acknowledgement](#term-acknowledgement-ack) &nbsp; `§10`
- [Active-active vs active-passive](#term-active-active-vs-active-passive) &nbsp; `§4`
- [Alert / on-call / pager](#term-alert-on-call-pager) &nbsp; `§14`
- [Anycast](#term-anycast) &nbsp; `§2`
- [API](#term-api-application-programming-interface) &nbsp; `§1`
- [API gateway](#term-api-gateway) &nbsp; `§4`
- [API key](#term-api-key) &nbsp; `§12`
- [API versioning](#term-api-versioning) &nbsp; `§11`
- [Application server](#term-application-server) &nbsp; `§3`
- [Authentication](#term-authentication-authn) &nbsp; `§12`
- [Authorization](#term-authorization-authz) &nbsp; `§12`
- [Autoscaling](#term-autoscaling) &nbsp; `§4`
- [Availability](#term-availability) &nbsp; `§6`
- [Availability vs reliability vs durability](#term-availability-vs-reliability-vs-durability) &nbsp; `§6`

</details>

<details>
<summary><b>B</b> &nbsp;·&nbsp; 21 terms</summary>

- [B-tree / LSM-tree](#term-b-tree-lsm-tree) &nbsp; `§7`
- [Back-of-the-envelope estimation](#term-back-of-the-envelope-estimation) &nbsp; `§5`
- [Backend for Frontend](#term-backend-for-frontend-bff) &nbsp; `§15`
- [Backpressure](#term-backpressure) &nbsp; `§5`
- [Backup / snapshot / point-in-time recovery](#term-backup-snapshot-point-in-time-recovery) &nbsp; `§7`
- [Bandwidth](#term-bandwidth) &nbsp; `§2`
- [Bandwidth vs latency vs throughput](#term-bandwidth-vs-latency-vs-throughput) &nbsp; `§2`
- [Bare metal / VM / container / serverless](#term-bare-metal-vm-container-serverless) &nbsp; `§4`
- [BASE](#term-base) &nbsp; `§7`
- [Benchmark / load test / stress test](#term-benchmark-load-test-stress-test) &nbsp; `§5`
- [BGP](#term-bgp) &nbsp; `§2`
- [Big-O notation](#term-big-o-notation) &nbsp; `§16`
- [Blast radius](#term-blast-radius) &nbsp; `§6`
- [Blob](#term-blob) &nbsp; `§7`
- [Blocking vs non-blocking I/O](#term-blocking-vs-non-blocking-i-o) &nbsp; `§1`
- [Bloom filter](#term-bloom-filter) &nbsp; `§7`
- [Bloom filter](#term-bloom-filter-2) &nbsp; `§16`
- [Bottleneck](#term-bottleneck) &nbsp; `§5`
- [Broker](#term-broker) &nbsp; `§10`
- [Browser cache / HTTP caching](#term-browser-cache-http-caching) &nbsp; `§8`
- [Bulkhead](#term-bulkhead) &nbsp; `§6`

</details>

<details>
<summary><b>C</b> &nbsp;·&nbsp; 42 terms</summary>

- [Cache](#term-cache) &nbsp; `§8`
- [Cache hit / miss](#term-cache-hit-miss) &nbsp; `§8`
- [Cache invalidation](#term-cache-invalidation) &nbsp; `§8`
- [Cache line, CPU cache](#term-cache-line-cpu-cache-l1-l2-l3) &nbsp; `§1`
- [Cache stampede / penetration / avalanche](#term-cache-stampede-penetration-avalanche) &nbsp; `§8`
- [Cache-aside](#term-cache-aside-lazy-loading) &nbsp; `§8`
- [CAP theorem](#term-cap-theorem) &nbsp; `§7`
- [Capacity planning](#term-capacity-planning) &nbsp; `§5`
- [Cascading failure](#term-cascading-failure) &nbsp; `§6`
- [CDN](#term-cdn-content-delivery-network) &nbsp; `§2`
- [CDN](#term-cdn) &nbsp; `§8`
- [Certificate / CA](#term-certificate-ca) &nbsp; `§12`
- [Chaos engineering](#term-chaos-engineering) &nbsp; `§6`
- [Checksum](#term-checksum) &nbsp; `§1`
- [CI / CD](#term-ci-cd) &nbsp; `§13`
- [Circuit breaker](#term-circuit-breaker) &nbsp; `§6`
- [Client](#term-client) &nbsp; `§3`
- [Client-server model](#term-client-server-model) &nbsp; `§3`
- [Clock skew / logical clocks](#term-clock-skew-logical-clocks) &nbsp; `§9`
- [Cloud computing](#term-cloud-computing) &nbsp; `§13`
- [Cluster](#term-cluster) &nbsp; `§4`
- [Common attacks](#term-common-attacks) &nbsp; `§12`
- [Common data formats](#term-common-data-formats) &nbsp; `§1`
- [Compression](#term-compression) &nbsp; `§1`
- [Concurrency](#term-concurrency-users) &nbsp; `§5`
- [Concurrency vs parallelism](#term-concurrency-vs-parallelism) &nbsp; `§1`
- [Congestion](#term-congestion) &nbsp; `§2`
- [Connection pool](#term-connection-pool) &nbsp; `§7`
- [Consensus](#term-consensus) &nbsp; `§9`
- [Consistency models](#term-consistency-models) &nbsp; `§7`
- [Consistent hashing](#term-consistent-hashing) &nbsp; `§9`
- [Consistent hashing](#term-consistent-hashing-2) &nbsp; `§16`
- [Container](#term-container) &nbsp; `§13`
- [Context switch](#term-context-switch) &nbsp; `§1`
- [Cookie](#term-cookie) &nbsp; `§3`
- [Core / thread](#term-core-thread) &nbsp; `§1`
- [CORS](#term-cors-cross-origin-resource-sharing) &nbsp; `§3`
- [Count-min sketch](#term-count-min-sketch) &nbsp; `§16`
- [CPU](#term-cpu-central-processing-unit) &nbsp; `§1`
- [CPU-bound vs I/O-bound](#term-cpu-bound-vs-i-o-bound) &nbsp; `§1`
- [CQRS](#term-cqrs) &nbsp; `§10`
- [Cron job / scheduler](#term-cron-job-scheduler) &nbsp; `§10`

</details>

<details>
<summary><b>D</b> &nbsp;·&nbsp; 22 terms</summary>

- [Dashboard](#term-dashboard) &nbsp; `§14`
- [Data center](#term-data-center) &nbsp; `§4`
- [Data locality](#term-data-locality) &nbsp; `§9`
- [Data size units](#term-data-size-units-powers-of-two) &nbsp; `§17`
- [Data warehouse / data lake](#term-data-warehouse-data-lake) &nbsp; `§7`
- [Database](#term-database-db) &nbsp; `§7`
- [DAU / MAU](#term-dau-mau) &nbsp; `§17`
- [DBMS](#term-dbms) &nbsp; `§7`
- [Dead-letter queue](#term-dead-letter-queue-dlq) &nbsp; `§10`
- [Deadlock](#term-deadlock) &nbsp; `§7`
- [Deployment strategies](#term-deployment-strategies) &nbsp; `§13`
- [DevOps / SRE](#term-devops-sre) &nbsp; `§13`
- [Disaster recovery](#term-disaster-recovery-dr) &nbsp; `§6`
- [Disk: HDD vs SSD](#term-disk-hdd-vs-ssd) &nbsp; `§1`
- [Distributed cache](#term-distributed-cache) &nbsp; `§8`
- [Distributed system](#term-distributed-system) &nbsp; `§9`
- [DNS](#term-dns-domain-name-system) &nbsp; `§2`
- [DNS TTL](#term-dns-ttl) &nbsp; `§2`
- [Docker](#term-docker) &nbsp; `§13`
- [Domain name / URL](#term-domain-name-url) &nbsp; `§2`
- [Domain-driven design](#term-domain-driven-design-ddd) &nbsp; `§15`
- [Durability](#term-durability) &nbsp; `§6`

</details>

<details>
<summary><b>E</b> &nbsp;·&nbsp; 16 terms</summary>

- [Edge server / edge computing](#term-edge-server-edge-computing) &nbsp; `§4`
- [Elasticity](#term-elasticity) &nbsp; `§6`
- [Encoding](#term-encoding-utf-8-ascii) &nbsp; `§1`
- [Encryption](#term-encryption) &nbsp; `§12`
- [Endpoint](#term-endpoint) &nbsp; `§11`
- [Environment: dev, staging, production](#term-environment-dev-staging-production) &nbsp; `§13`
- [Error budget](#term-error-budget) &nbsp; `§14`
- [Estimation formulas](#term-estimation-formulas) &nbsp; `§17`
- [ETL / ELT](#term-etl-elt) &nbsp; `§7`
- [Event](#term-event) &nbsp; `§10`
- [Event sourcing](#term-event-sourcing) &nbsp; `§10`
- [Event-driven architecture](#term-event-driven-architecture) &nbsp; `§10`
- [Event-driven architecture](#term-event-driven-architecture-2) &nbsp; `§15`
- [Eventual consistency](#term-eventual-consistency) &nbsp; `§9`
- [Eviction policy](#term-eviction-policy) &nbsp; `§8`
- [Exactly-once / at-least-once / at-most-once](#term-exactly-once-at-least-once-at-most-once) &nbsp; `§9`

</details>

<details>
<summary><b>F</b> &nbsp;·&nbsp; 9 terms</summary>

- [Failover](#term-failover) &nbsp; `§4`
- [Fan-out / fan-in](#term-fan-out-fan-in) &nbsp; `§9`
- [Fault tolerance](#term-fault-tolerance) &nbsp; `§6`
- [Fault vs failure](#term-fault-vs-failure) &nbsp; `§6`
- [File system](#term-file-system) &nbsp; `§1`
- [Firewall](#term-firewall) &nbsp; `§2`
- [Foreign key](#term-foreign-key) &nbsp; `§7`
- [Frontend / backend](#term-frontend-backend) &nbsp; `§3`
- [Full-text search](#term-full-text-search) &nbsp; `§7`

</details>

<details>
<summary><b>G</b> &nbsp;·&nbsp; 8 terms</summary>

- [Gateway](#term-gateway) &nbsp; `§2`
- [geoDNS](#term-geodns) &nbsp; `§2`
- [Geohash / quadtree](#term-geohash-quadtree) &nbsp; `§16`
- [Golden signals](#term-golden-signals) &nbsp; `§14`
- [Gossip protocol](#term-gossip-protocol) &nbsp; `§9`
- [Graceful degradation](#term-graceful-degradation) &nbsp; `§6`
- [Graph](#term-graph) &nbsp; `§16`
- [GraphQL](#term-graphql) &nbsp; `§11`

</details>

<details>
<summary><b>H</b> &nbsp;·&nbsp; 19 terms</summary>

- [Hash function](#term-hash-function) &nbsp; `§1`
- [Hash table](#term-hash-table-dictionary) &nbsp; `§16`
- [Hashing vs encryption](#term-hashing-vs-encryption) &nbsp; `§12`
- [Health check](#term-health-check) &nbsp; `§4`
- [Health check / heartbeat](#term-health-check-heartbeat) &nbsp; `§14`
- [Heap / priority queue](#term-heap-priority-queue) &nbsp; `§16`
- [Heartbeat](#term-heartbeat) &nbsp; `§9`
- [Hexagonal / clean architecture](#term-hexagonal-clean-architecture) &nbsp; `§15`
- [High availability](#term-high-availability-ha) &nbsp; `§6`
- [Horizontal scaling](#term-horizontal-scaling-scale-out) &nbsp; `§6`
- [Hot / warm / cold standby](#term-hot-warm-cold-standby) &nbsp; `§4`
- [Hot spot / hot key](#term-hot-spot-hot-key) &nbsp; `§7`
- [HTTP](#term-http-hypertext-transfer-protocol) &nbsp; `§3`
- [HTTP headers](#term-http-headers) &nbsp; `§3`
- [HTTP methods](#term-http-methods) &nbsp; `§3`
- [HTTP status codes](#term-http-status-codes) &nbsp; `§3`
- [HTTP/1.1, HTTP/2, HTTP/3](#term-http-1-1-http-2-http-3) &nbsp; `§3`
- [HTTPS](#term-https) &nbsp; `§3`
- [HyperLogLog](#term-hyperloglog) &nbsp; `§16`

</details>

<details>
<summary><b>I</b> &nbsp;·&nbsp; 11 terms</summary>

- [I/O](#term-i-o-input-output) &nbsp; `§1`
- [Idempotency](#term-idempotency) &nbsp; `§9`
- [Idempotency key](#term-idempotency-key) &nbsp; `§11`
- [Idempotent consumer / outbox pattern](#term-idempotent-consumer-outbox-pattern) &nbsp; `§15`
- [In-memory cache](#term-in-memory-cache) &nbsp; `§8`
- [Incident / postmortem](#term-incident-postmortem) &nbsp; `§14`
- [Index](#term-index) &nbsp; `§7`
- [Infrastructure as Code](#term-infrastructure-as-code-iac) &nbsp; `§13`
- [Input validation / sanitization](#term-input-validation-sanitization) &nbsp; `§12`
- [IP address](#term-ip-address) &nbsp; `§2`
- [Isolation levels](#term-isolation-levels) &nbsp; `§7`

</details>

<details>
<summary><b>J</b> &nbsp;·&nbsp; 2 terms</summary>

- [Jitter](#term-jitter) &nbsp; `§2`
- [JWT](#term-jwt-json-web-token) &nbsp; `§12`

</details>

<details>
<summary><b>K</b> &nbsp;·&nbsp; 3 terms</summary>

- [Keep-alive](#term-keep-alive) &nbsp; `§3`
- [Kernel](#term-kernel) &nbsp; `§1`
- [Kubernetes](#term-kubernetes-k8s) &nbsp; `§13`

</details>

<details>
<summary><b>L</b> &nbsp;·&nbsp; 18 terms</summary>

- [L4 vs L7 load balancer](#term-l4-vs-l7-load-balancer) &nbsp; `§4`
- [Latency](#term-latency) &nbsp; `§2`
- [Latency](#term-latency-2) &nbsp; `§5`
- [Latency numbers worth remembering](#term-latency-numbers-worth-remembering-approximate) &nbsp; `§17`
- [Layered architecture](#term-layered-n-tier-architecture) &nbsp; `§15`
- [Leader election](#term-leader-election) &nbsp; `§9`
- [Least privilege](#term-least-privilege) &nbsp; `§12`
- [Linked list / queue / stack](#term-linked-list-queue-stack) &nbsp; `§16`
- [Little's Law](#term-little-s-law) &nbsp; `§5`
- [Load](#term-load) &nbsp; `§5`
- [Load balancer](#term-load-balancer-lb) &nbsp; `§4`
- [Load balancing algorithms](#term-load-balancing-algorithms) &nbsp; `§16`
- [Locking: optimistic vs pessimistic](#term-locking-optimistic-vs-pessimistic) &nbsp; `§7`
- [Log levels](#term-log-levels) &nbsp; `§14`
- [Logging](#term-logging) &nbsp; `§14`
- [Long polling / Server-Sent Events](#term-long-polling-server-sent-events-sse) &nbsp; `§3`
- [Long polling / WebSocket / SSE / push notification](#term-long-polling-websocket-sse-push-notification) &nbsp; `§11`
- [LRU cache](#term-lru-cache) &nbsp; `§16`

</details>

<details>
<summary><b>M</b> &nbsp;·&nbsp; 13 terms</summary>

- [Managed service](#term-managed-service) &nbsp; `§13`
- [Master-slave / leader-follower](#term-master-slave-leader-follower) &nbsp; `§15`
- [Memoization](#term-memoization) &nbsp; `§8`
- [Merkle tree](#term-merkle-tree) &nbsp; `§16`
- [Message queue](#term-message-queue) &nbsp; `§10`
- [Metrics](#term-metrics) &nbsp; `§14`
- [MFA / 2FA](#term-mfa-2fa) &nbsp; `§12`
- [Microservices](#term-microservices) &nbsp; `§15`
- [Monitoring vs observability](#term-monitoring-vs-observability) &nbsp; `§14`
- [Monolith](#term-monolith) &nbsp; `§15`
- [MTTR / MTBF](#term-mttr-mtbf) &nbsp; `§14`
- [Multi-tenancy](#term-multi-tenancy) &nbsp; `§13`
- [MVC](#term-mvc) &nbsp; `§15`

</details>

<details>
<summary><b>N</b> &nbsp;·&nbsp; 8 terms</summary>

- [N+1 query problem](#term-n-1-query-problem) &nbsp; `§5`
- [NAT](#term-nat-network-address-translation) &nbsp; `§2`
- [Network](#term-network) &nbsp; `§2`
- [Network partition](#term-network-partition) &nbsp; `§9`
- [Node / instance / host](#term-node-instance-host) &nbsp; `§4`
- [Node / peer](#term-node-peer) &nbsp; `§9`
- [Normalization / denormalization](#term-normalization-denormalization) &nbsp; `§7`
- [NoSQL](#term-nosql) &nbsp; `§7`

</details>

<details>
<summary><b>O</b> &nbsp;·&nbsp; 10 terms</summary>

- [OAuth 2.0 / OpenID Connect](#term-oauth-2-0-openid-connect) &nbsp; `§12`
- [Object storage / S3](#term-object-storage-s3) &nbsp; `§13`
- [Observability](#term-observability) &nbsp; `§14`
- [OLTP vs OLAP](#term-oltp-vs-olap) &nbsp; `§7`
- [On-premises vs cloud](#term-on-premises-vs-cloud) &nbsp; `§4`
- [OpenAPI / Swagger](#term-openapi-swagger) &nbsp; `§11`
- [Operating system](#term-operating-system-os) &nbsp; `§1`
- [Orchestration vs choreography](#term-orchestration-vs-choreography) &nbsp; `§9`
- [Origin](#term-origin) &nbsp; `§8`
- [OSI model and TCP/IP model](#term-osi-model-and-tcp-ip-model) &nbsp; `§2`

</details>

<details>
<summary><b>P</b> &nbsp;·&nbsp; 19 terms</summary>

- [PACELC](#term-pacelc) &nbsp; `§7`
- [Packet](#term-packet) &nbsp; `§2`
- [Packet loss](#term-packet-loss) &nbsp; `§2`
- [Pagination](#term-pagination) &nbsp; `§11`
- [Partition / consumer group](#term-partition-consumer-group) &nbsp; `§10`
- [Payload](#term-payload) &nbsp; `§11`
- [Peak vs average load](#term-peak-vs-average-load) &nbsp; `§5`
- [Peer-to-peer](#term-peer-to-peer-p2p) &nbsp; `§2`
- [Percentiles: p50, p95, p99](#term-percentiles-p50-p95-p99) &nbsp; `§5`
- [Port](#term-port) &nbsp; `§2`
- [Primary key](#term-primary-key) &nbsp; `§7`
- [Process](#term-process) &nbsp; `§1`
- [Producer / consumer](#term-producer-consumer) &nbsp; `§10`
- [Profiling](#term-profiling) &nbsp; `§5`
- [Protocol](#term-protocol) &nbsp; `§2`
- [Provisioning / over-provisioning](#term-provisioning-over-provisioning) &nbsp; `§4`
- [Proxy](#term-proxy) &nbsp; `§2`
- [Pub-sub / observer](#term-pub-sub-observer) &nbsp; `§15`
- [Public vs private IP](#term-public-vs-private-ip) &nbsp; `§2`

</details>

<details>
<summary><b>Q</b> &nbsp;·&nbsp; 2 terms</summary>

- [Query / SQL / join](#term-query-sql-join) &nbsp; `§7`
- [Quorum](#term-quorum) &nbsp; `§9`

</details>

<details>
<summary><b>R</b> &nbsp;·&nbsp; 29 terms</summary>

- [RAM](#term-ram-memory) &nbsp; `§1`
- [Rate limit headers](#term-rate-limit-headers) &nbsp; `§11`
- [Rate limiting](#term-rate-limiting) &nbsp; `§5`
- [Rate limiting algorithms](#term-rate-limiting-algorithms) &nbsp; `§16`
- [RBAC / ABAC](#term-rbac-abac) &nbsp; `§12`
- [Read-through / write-through / write-back / write-around](#term-read-through-write-through-write-back-write-around) &nbsp; `§8`
- [Read/write ratio](#term-read-write-ratio) &nbsp; `§17`
- [RED and USE methods](#term-red-and-use-methods) &nbsp; `§14`
- [Redirect](#term-redirect) &nbsp; `§3`
- [Redundancy](#term-redundancy) &nbsp; `§4`
- [Region / Availability Zone](#term-region-availability-zone-az) &nbsp; `§4`
- [Relational database](#term-relational-database-sql-rdbms) &nbsp; `§7`
- [Reliability](#term-reliability) &nbsp; `§6`
- [Replication](#term-replication) &nbsp; `§7`
- [Replication lag](#term-replication-lag) &nbsp; `§7`
- [Replication topologies](#term-replication-topologies) &nbsp; `§9`
- [Resharding](#term-resharding) &nbsp; `§7`
- [Response time vs latency](#term-response-time-vs-latency) &nbsp; `§5`
- [REST](#term-rest) &nbsp; `§11`
- [REST / GraphQL / gRPC](#term-rest-graphql-grpc) &nbsp; `§3`
- [Retry, timeout, backoff](#term-retry-timeout-backoff) &nbsp; `§6`
- [Reverse proxy](#term-reverse-proxy) &nbsp; `§4`
- [Rollback](#term-rollback) &nbsp; `§13`
- [Router](#term-router) &nbsp; `§2`
- [RPC / gRPC](#term-rpc-grpc) &nbsp; `§11`
- [RTO / RPO](#term-rto-rpo) &nbsp; `§6`
- [RTT](#term-rtt-round-trip-time) &nbsp; `§2`
- [Rule of thumb for availability math](#term-rule-of-thumb-for-availability-math) &nbsp; `§17`
- [Runbook](#term-runbook) &nbsp; `§14`

</details>

<details>
<summary><b>S</b> &nbsp;·&nbsp; 40 terms</summary>

- [Saga pattern](#term-saga-pattern) &nbsp; `§9`
- [Salt](#term-salt) &nbsp; `§12`
- [Scalability](#term-scalability) &nbsp; `§6`
- [Schema](#term-schema) &nbsp; `§7`
- [SDK](#term-sdk) &nbsp; `§11`
- [Seconds in common periods](#term-seconds-in-common-periods) &nbsp; `§17`
- [Secrets management](#term-secrets-management) &nbsp; `§12`
- [Serialization / deserialization](#term-serialization-deserialization) &nbsp; `§1`
- [Server](#term-server) &nbsp; `§3`
- [Server](#term-server-2) &nbsp; `§4`
- [Serverless / FaaS](#term-serverless-faas) &nbsp; `§13`
- [Serverless architecture](#term-serverless-architecture) &nbsp; `§15`
- [Service discovery](#term-service-discovery) &nbsp; `§9`
- [Service-oriented architecture](#term-service-oriented-architecture-soa) &nbsp; `§15`
- [Session](#term-session) &nbsp; `§3`
- [Shard key / partition key](#term-shard-key-partition-key) &nbsp; `§7`
- [Sharding](#term-sharding-partitioning) &nbsp; `§7`
- [Shared-nothing](#term-shared-nothing) &nbsp; `§15`
- [Sidecar / service mesh](#term-sidecar-service-mesh) &nbsp; `§9`
- [Sidecar, ambassador, adapter](#term-sidecar-ambassador-adapter) &nbsp; `§15`
- [Single point of failure](#term-single-point-of-failure-spof) &nbsp; `§4`
- [SLI / SLO / SLA](#term-sli-slo-sla) &nbsp; `§6`
- [SOAP](#term-soap) &nbsp; `§11`
- [Sorting and searching](#term-sorting-and-searching) &nbsp; `§16`
- [SPA / SSR / SSG](#term-spa-ssr-ssg) &nbsp; `§3`
- [Split brain](#term-split-brain) &nbsp; `§9`
- [SSO](#term-sso-single-sign-on) &nbsp; `§12`
- [Stale data](#term-stale-data) &nbsp; `§8`
- [Stateless vs stateful](#term-stateless-vs-stateful) &nbsp; `§3`
- [Static vs dynamic content](#term-static-vs-dynamic-content) &nbsp; `§3`
- [Sticky session](#term-sticky-session-session-affinity) &nbsp; `§4`
- [Storage types](#term-storage-types) &nbsp; `§7`
- [Strangler fig pattern](#term-strangler-fig-pattern) &nbsp; `§15`
- [Stream processing vs batch processing](#term-stream-processing-vs-batch-processing) &nbsp; `§10`
- [Strong consistency](#term-strong-consistency) &nbsp; `§9`
- [Subnet / CIDR](#term-subnet-cidr) &nbsp; `§2`
- [Switch](#term-switch) &nbsp; `§2`
- [Symmetric vs asymmetric encryption](#term-symmetric-vs-asymmetric-encryption) &nbsp; `§12`
- [Synchronous vs asynchronous](#term-synchronous-vs-asynchronous) &nbsp; `§10`
- [Synchronous vs asynchronous replication](#term-synchronous-vs-asynchronous-replication) &nbsp; `§7`

</details>

<details>
<summary><b>T</b> &nbsp;·&nbsp; 22 terms</summary>

- [Table, row, column](#term-table-row-column) &nbsp; `§7`
- [Tail latency](#term-tail-latency) &nbsp; `§5`
- [TCP](#term-tcp-transmission-control-protocol) &nbsp; `§2`
- [TCP three-way handshake](#term-tcp-three-way-handshake) &nbsp; `§2`
- [Thread vs process](#term-thread-vs-process) &nbsp; `§1`
- [Three-tier architecture](#term-three-tier-architecture) &nbsp; `§15`
- [Throttling](#term-throttling) &nbsp; `§5`
- [Throughput](#term-throughput) &nbsp; `§2`
- [Throughput](#term-throughput-2) &nbsp; `§5`
- [Throughput vs ordering trade-off](#term-throughput-vs-ordering-trade-off) &nbsp; `§10`
- [Thundering herd](#term-thundering-herd) &nbsp; `§6`
- [Tier](#term-tier) &nbsp; `§4`
- [Time units](#term-time-units) &nbsp; `§17`
- [Time-series database](#term-time-series-database) &nbsp; `§7`
- [TLS / SSL](#term-tls-ssl) &nbsp; `§3`
- [Topic / pub-sub](#term-topic-pub-sub) &nbsp; `§10`
- [Tracing / distributed tracing](#term-tracing-distributed-tracing) &nbsp; `§14`
- [Transaction](#term-transaction) &nbsp; `§7`
- [Tree / B-tree / trie](#term-tree-b-tree-trie) &nbsp; `§16`
- [TTL](#term-ttl-time-to-live) &nbsp; `§8`
- [Twelve-factor app](#term-twelve-factor-app) &nbsp; `§15`
- [Two-phase commit](#term-two-phase-commit-2pc) &nbsp; `§9`

</details>

<details>
<summary><b>U</b> &nbsp;·&nbsp; 3 terms</summary>

- [UDP](#term-udp-user-datagram-protocol) &nbsp; `§2`
- [Unique ID generation](#term-unique-id-generation) &nbsp; `§16`
- [Utilization / saturation](#term-utilization-saturation) &nbsp; `§5`

</details>

<details>
<summary><b>V</b> &nbsp;·&nbsp; 8 terms</summary>

- [Vector clock / CRDT](#term-vector-clock-crdt) &nbsp; `§9`
- [Vendor lock-in](#term-vendor-lock-in) &nbsp; `§13`
- [Vertical scaling](#term-vertical-scaling-scale-up) &nbsp; `§6`
- [Vertical vs horizontal partitioning](#term-vertical-vs-horizontal-partitioning) &nbsp; `§7`
- [Virtual machine](#term-virtual-machine-vm) &nbsp; `§13`
- [Virtual memory / swap](#term-virtual-memory-swap) &nbsp; `§1`
- [VPC](#term-vpc) &nbsp; `§13`
- [VPN](#term-vpn) &nbsp; `§2`

</details>

<details>
<summary><b>W</b> &nbsp;·&nbsp; 8 terms</summary>

- [WAF](#term-waf-web-application-firewall) &nbsp; `§12`
- [Warm-up / cold start](#term-warm-up-cold-start) &nbsp; `§5`
- [Web server](#term-web-server) &nbsp; `§3`
- [Web server vs application server](#term-web-server-vs-application-server) &nbsp; `§3`
- [Webhook](#term-webhook) &nbsp; `§10`
- [WebSocket](#term-websocket) &nbsp; `§3`
- [Worker / background job](#term-worker-background-job) &nbsp; `§10`
- [Write-ahead log](#term-write-ahead-log-wal) &nbsp; `§7`

</details>

<details>
<summary><b>Z</b> &nbsp;·&nbsp; 1 terms</summary>

- [Zero trust](#term-zero-trust) &nbsp; `§12`

</details>

[⬆ Back to contents](#-contents)

---

## ➕ How to grow this glossary

When you meet a new term in a chapter, add it under the right section with:

1. A one-line **plain definition**.
2. A short **example or analogy**.
3. A **level tag** (🟢 Basic, 🟡 Intermediate, 🔴 Advanced).

<div align="center">

🟦🟩🟨🟧🟥🟪🟦🟩🟨🟧🟥🟪🟦🟩🟨🟧🟥🟪

[📚 System Design index](SD/README.md) · [⬆ Back to top](#-computer-systems-networking--system-design-glossary)

</div>
