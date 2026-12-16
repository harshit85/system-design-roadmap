# System Design Roadmap

A step-by-step path through 57 system design topics, from first principles to interview practice. Each topic links to a free written lesson, and many also have a video.

It is written for software engineers preparing for a system design interview, or anyone who wants to understand how large systems are put together.

## How to use it

1. Go through the stages in order. Later ones build on earlier ones.
2. Tick a topic once you can explain it out loud without notes. Fork this repository to keep your own ticks.
3. Answer the questions at the end of a stage before moving on.
4. Where a stage has a practice question, sketch your own design first, then compare it with the solution.

A comfortable pace is one stage a week.

## The path

```mermaid
flowchart TD
  s1["1. Foundations"]
  s2["2. Networking and APIs"]
  s3["3. Traffic and caching"]
  s4["4. Data and storage"]
  s5["5. Distributed systems"]
  s6["6. Messaging and processing"]
  s7["7. Reliability and operations"]
  s8["8. Security and architecture"]
  s1 --> s2 --> s3 --> s4 --> s5 --> s6 --> s7 --> s8
```

1. [Foundations](#1-foundations)
2. [Networking and APIs](#2-networking-and-apis)
3. [Traffic and caching](#3-traffic-and-caching)
4. [Data and storage](#4-data-and-storage)
5. [Distributed systems](#5-distributed-systems)
6. [Messaging and processing](#6-messaging-and-processing)
7. [Reliability and operations](#7-reliability-and-operations)
8. [Security and architecture](#8-security-and-architecture)

## 1. Foundations

Learn how to think about a design before learning any tool.

- [ ] **[How to approach a design interview](https://systemdesignbites.com/concepts/interview-framework)**: A design interview is a guided conversation.
- [ ] **[Scalability: scaling up and out](https://systemdesignbites.com/concepts/scalability)**: A system scales if you can give it more machines or bigger ones and it handles more work.
- [ ] **[Latency, throughput and percentiles](https://systemdesignbites.com/concepts/latency-throughput)**: Latency is how long one request takes.
- [ ] **[Availability, reliability and the nines](https://systemdesignbites.com/concepts/availability)**: Availability is the share of time the system answers.
- [ ] **[Back-of-the-envelope estimation](https://systemdesignbites.com/concepts/estimation)**: Quick, rough arithmetic that tells you the size of the problem, like guessing how many buses a school trip needs.
- [ ] **[CAP and PACELC](https://systemdesignbites.com/concepts/cap-theorem)**: When two halves of a system cannot talk to each other, you must choose: refuse some requests so nobody sees conflicting data, or answer anyway and sort out differences later.

**Before you move on, can you answer these?**

- Why is "it depends" only half an answer?
- What would you estimate before drawing a single box?
- What do you give up when the network splits?

**Practise:** [Design a link shortener](https://systemdesignbites.com/questions/url-shortener)

## 2. Networking and APIs

Every design is machines talking to each other, so know what happens on the wire.

- [ ] **[What happens when you type a URL](https://systemdesignbites.com/concepts/url-journey)**: You type example.com and press Enter.
- [ ] **[DNS: Turning Domain Names into IP Addresses](https://systemdesignbites.com/concepts/dns)**: DNS is the internet’s phonebook. ([video](https://youtu.be/qOt12KGAhas))
- [ ] **[TCP: reliable delivery, step by step](https://systemdesignbites.com/concepts/tcp)**: TCP makes a messy network behave like a reliable pipe. ([video](https://youtu.be/MWF3_u7DAPM))
- [ ] **[UDP: fast, simple and unreliable by design](https://systemdesignbites.com/concepts/udp)**: UDP is dropping postcards into a postbox. ([video](https://youtu.be/3hxEkNPHbRo))
- [ ] **[HTTP and TLS: how a web request is made and secured](https://systemdesignbites.com/concepts/http-tls)**: HTTP is the language of questions and answers between a browser and a server: “GET me this page.” TLS is the sealed envelope around those messages. ([video](https://youtu.be/mGT5k7LxffQ))
- [ ] **[REST, gRPC and GraphQL](https://systemdesignbites.com/concepts/api-styles)**: Three ways for programs to ask each other for things: REST uses addresses for objects, gRPC calls functions on another machine, and GraphQL lets the caller say exactly which fields it wants. ([video](https://youtu.be/zHDF840bX4o))
- [ ] **[API design: pagination and idempotency](https://systemdesignbites.com/concepts/api-design)**: A good API lets you ask for a page at a time, and lets you safely press “send” again when you are not sure it worked. ([video](https://youtu.be/_d0rrasW-eo))
- [ ] **[Polling, long polling, SSE and WebSockets](https://systemdesignbites.com/concepts/realtime)**: How does a screen learn something changed? ([video](https://youtu.be/zSFrVSHJ-R0))
- [ ] **[API gateway and reverse proxy](https://systemdesignbites.com/concepts/api-gateway-concept)**: A reception desk for your services: visitors come to one door, get checked, and are sent to the right office. ([video](https://youtu.be/njfyZXhJ5I8))

**Before you move on, can you answer these?**

- What happens between typing a URL and seeing the page?
- When would you pick UDP over TCP?
- How does a client learn about new data without asking again and again?

## 3. Traffic and caching

The cheapest request is the one your database never sees.

- [ ] **[Load balancing](https://systemdesignbites.com/concepts/load-balancing)**: A supermarket worker who sends each shopper to a free checkout, and skips the one that is closed. ([video](https://youtu.be/IDj32WMo6HM))
- [ ] **[Content delivery networks](https://systemdesignbites.com/concepts/cdn)**: Instead of every customer driving to one factory, shops near their homes keep stock of popular items. ([video](https://youtu.be/AQ1kPprLCSI))
- [ ] **[Caching strategies](https://systemdesignbites.com/concepts/caching)**: Keeping the things you use often on your desk instead of walking to the filing room every time. ([video](https://youtu.be/qbCuTgVPvls))
- [ ] **[Eviction, invalidation and stampedes](https://systemdesignbites.com/concepts/cache-invalidation)**: A desk has limited space, so you throw out what you have not touched, replace notes that went out of date, and avoid everyone running to the filing room at once. ([video](https://youtu.be/UiCi-TLzbH4))
- [ ] **[Rate limiting](https://systemdesignbites.com/concepts/rate-limiting)**: A theme park ride that lets a fixed number of people on each minute, so it never gets dangerously crowded. ([video](https://youtu.be/5LKsOc3qOx0))
- [ ] **[Consistent hashing](https://systemdesignbites.com/concepts/consistent-hashing)**: Seats around a round table: each guest takes dishes from the nearest cook clockwise. ([video](https://youtu.be/EbfSlgxp94U))

**Before you move on, can you answer these?**

- Where can a cache sit, and what goes stale at each place?
- What happens when a popular cache key expires?
- How do you add a cache server without moving every key?

**Practise:** [Design a rate limiter](https://systemdesignbites.com/questions/rate-limiter)

## 4. Data and storage

Most hard design decisions are really data decisions.

- [ ] **[SQL and NoSQL databases](https://systemdesignbites.com/concepts/sql-nosql)**: A relational database is a set of neat linked spreadsheets with strict rules. ([video](https://youtu.be/pi2xdXW8wIA))
- [ ] **[Database indexes](https://systemdesignbites.com/concepts/indexing)**: The index at the back of a book: instead of reading every page, you look up the word and jump to the page. ([video](https://youtu.be/O8tXnY65m6o))
- [ ] **[Transactions and isolation levels](https://systemdesignbites.com/concepts/transactions)**: Moving money between accounts must happen completely or not at all, and nobody should see it half done. ([video](https://youtu.be/K7WALFRIiSE))
- [ ] **[Replication](https://systemdesignbites.com/concepts/replication)**: Keeping photocopies of an important notebook in other rooms. ([video](https://youtu.be/jVgf7aO7TtQ))
- [ ] **[Sharding and partitioning](https://systemdesignbites.com/concepts/sharding)**: A library too big for one building splits books across branches: A to F here, G to M there. ([video](https://youtu.be/8Oglk8vg7ns))
- [ ] **[B-trees and LSM trees](https://systemdesignbites.com/concepts/storage-engines)**: One keeps a tidy filing cabinet and puts each paper in its exact place. ([video](https://youtu.be/upr7SbpU7Ow))
- [ ] **[Object and blob storage](https://systemdesignbites.com/concepts/object-storage)**: A huge warehouse where you hand in a box, get a ticket, and fetch the box later by its ticket. ([video](https://youtu.be/ZpI0-iRTCYM))
- [ ] **[Search and inverted indexes](https://systemdesignbites.com/concepts/search-indexes)**: Instead of reading every document to find “banana”, keep a list under “banana” of every document that mentions it.

**Before you move on, can you answer these?**

- How do you choose a partition key, and what breaks if you choose badly?
- Why does an index make reads faster and writes slower?
- What can a replica show a user right after they save?

**Practise:** [Design cloud file storage](https://systemdesignbites.com/questions/file-storage)

## 5. Distributed systems

Now more than one machine has to agree, and any of them can be slow or dead.

- [ ] **[Consistency models](https://systemdesignbites.com/concepts/consistency-models)**: How soon, and in what order, do people see a change?
- [ ] **[Quorums](https://systemdesignbites.com/concepts/quorums)**: A committee decision counts when enough members agree, so any two meetings share at least one person who remembers.
- [ ] **[Consensus and leader election](https://systemdesignbites.com/concepts/consensus)**: A group of servers agreeing on one thing, such as who is in charge, even when some are down or messages are slow.
- [ ] **[Distributed transactions and sagas](https://systemdesignbites.com/concepts/distributed-transactions)**: Booking a flight and a hotel from two companies: if the hotel fails, you cancel the flight.
- [ ] **[Distributed locks and leases](https://systemdesignbites.com/concepts/distributed-locks)**: A key to a shared room that expires after a while, so the room is not locked forever if someone walks off with it.
- [ ] **[Clocks and ordering events](https://systemdesignbites.com/concepts/time-ordering)**: Everyone’s watch is slightly wrong, so “who spoke first” cannot be settled by comparing watches.
- [ ] **[Generating unique IDs](https://systemdesignbites.com/concepts/unique-ids)**: Giving every parcel a number that no other parcel anywhere will ever get, even when many counters issue them.
- [ ] **[Bloom filters and approximate counting](https://systemdesignbites.com/concepts/bloom-filters)**: A quick bouncer who can say “definitely not on the list” or “probably on the list”, using very little memory.
- [ ] **[Geospatial indexing](https://systemdesignbites.com/concepts/geospatial)**: Cut the map into squares and file each place under its square, so you only look around where you are.

**Before you move on, can you answer these?**

- What does a quorum guarantee, and what does it not?
- Why can a distributed lock fail even when the code is correct?
- Why can you not order events by wall-clock time?

## 6. Messaging and processing

Move slow work out of the request, then deal with messages that arrive twice or late.

- [ ] **[Message queues](https://systemdesignbites.com/concepts/message-queues)**: An order slip rail in a kitchen: waiters clip orders and move on; cooks take them when free.
- [ ] **[Publish/subscribe and event streams](https://systemdesignbites.com/concepts/pub-sub)**: A radio station: it broadcasts once and every tuned-in listener hears it.
- [ ] **[Delivery guarantees](https://systemdesignbites.com/concepts/delivery-semantics)**: Did the letter arrive never, once, or twice?
- [ ] **[Outbox pattern and change data capture](https://systemdesignbites.com/concepts/outbox-cdc)**: Write the letter and put it in your own out-tray in one go; a postman collects the tray later.
- [ ] **[Event sourcing and CQRS](https://systemdesignbites.com/concepts/event-sourcing)**: A bank statement keeps every transaction; the balance is just their sum.
- [ ] **[Batch and stream processing](https://systemdesignbites.com/concepts/batch-stream)**: Washing all the clothes on Sunday, or rinsing each cup as soon as you use it.

**Before you move on, can you answer these?**

- How do you make a consumer safe to run twice on the same message?
- How do you save a row and publish an event without losing one of them?
- When is a batch job better than a stream?

**Practise:** [Design a notification service](https://systemdesignbites.com/questions/notification-service) · [Design a personalized news feed](https://systemdesignbites.com/questions/news-feed)

## 7. Reliability and operations

A design is finished when you can say how it fails and how you would know.

- [ ] **[Timeouts, retries and backoff](https://systemdesignbites.com/concepts/timeouts-retries)**: If nobody answers the phone, hang up after a while, wait a bit longer each time, and give up eventually.
- [ ] **[Circuit breakers and bulkheads](https://systemdesignbites.com/concepts/circuit-breakers)**: An electrical fuse stops a fault from burning the house; watertight compartments stop one leak sinking the ship.
- [ ] **[Backpressure and load shedding](https://systemdesignbites.com/concepts/backpressure)**: A full café stops seating people at the door instead of taking orders it cannot cook.
- [ ] **[Redundancy and failover](https://systemdesignbites.com/concepts/failover)**: A spare driver in the cab who takes the wheel if the first one cannot.
- [ ] **[Multiple regions and disaster recovery](https://systemdesignbites.com/concepts/multi-region)**: Keeping a second shop in another city so a flood in one does not close the business.
- [ ] **[Observability: logs, metrics and traces](https://systemdesignbites.com/concepts/observability)**: A car’s dashboard, its service diary and a GPS track of one journey.
- [ ] **[Safe deployments and migrations](https://systemdesignbites.com/concepts/deployments)**: Change one wheel at a time, check the car still drives, and keep the old wheel in the boot.

**Before you move on, can you answer these?**

- Why can retries turn a small outage into a large one?
- What should a service do when a dependency is slow, not down?
- How would you roll back a schema change?

## 8. Security and architecture

Protect the system, then decide how to split it.

- [ ] **[Authentication and authorisation](https://systemdesignbites.com/concepts/authentication)**: Authentication checks your ID at the door.
- [ ] **[Encryption and secrets](https://systemdesignbites.com/concepts/encryption)**: A locked bag while the letter travels, a locked drawer where it is kept, and the keys held somewhere safe.
- [ ] **[Common attacks and defences](https://systemdesignbites.com/concepts/web-security)**: Know the usual tricks burglars use, and fit the matching locks.
- [ ] **[Monoliths and microservices](https://systemdesignbites.com/concepts/microservices)**: One big kitchen where everyone cooks together, or several small kitchens that each own a dish and pass plates between them.
- [ ] **[Service discovery and containers](https://systemdesignbites.com/concepts/service-discovery)**: A live phone book: services register when they start and callers look up who is available now.
- [ ] **[Serverless and edge computing](https://systemdesignbites.com/concepts/serverless)**: Taking taxis instead of owning a car: you pay per trip and never park.

**Before you move on, can you answer these?**

- What is the difference between authentication and authorisation?
- What problem would make you split a monolith?
- How do services find each other when instances come and go?

## Interview practice

These full solutions are free:

- [Design a link shortener](https://systemdesignbites.com/questions/url-shortener): Turn long links into tiny, fast redirects that last.
- [Design a rate limiter](https://systemdesignbites.com/questions/rate-limiter): Protect an API without punishing bursts of good traffic.
- [Design a notification service](https://systemdesignbites.com/questions/notification-service): Deliver the right message, on the right channel, at the right time.
- [Design a personalized news feed](https://systemdesignbites.com/questions/news-feed): Balance fresh posts with fast, personalized timelines.
- [Design cloud file storage](https://systemdesignbites.com/questions/file-storage): Sync files reliably across devices and network hiccups.

There are 25 more on the [question list](https://systemdesignbites.com/questions); their full solutions need a paid plan.

## More

- [All lessons](https://systemdesignbites.com/concepts)
- [Simulators](https://systemdesignbites.com/playground.html): try load balancing, caching, rate limiting and consistent hashing in the browser
- [SystemDesignBites on YouTube](https://www.youtube.com/channel/UCwWLZ8mABw0r-Zuqy10UsOg)

Found a mistake or a missing topic? Open an issue.
## License

This roadmap is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). If you reuse it, please credit SystemDesignBites and link to https://systemdesignbites.com.
