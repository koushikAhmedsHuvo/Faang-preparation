# FAANG / Big Tech Interview Prep Plan (v2: CS Fundamentals soho)

**Start:** Fri, 01 Jan 2027  |  **Daily time:** 2 hours  |  **Duration:** 3 setup days + 22 weeks (ends Sun, 06 Jun 2027)
**Target:** SDE-1/SDE-2 level (about 2 years experience): Google, Amazon, Meta, Apple, Netflix ar similar big tech.

> v2-te ja notun: **SQL ar DB design, DB internals, Networking, Operating Systems, Computer Architecture, OOP/language depth, Distributed Systems** - shobgulo day-by-day deep track hishebe add kora hoyechhe (Week 1-8). System design (LLD/HLD) Week 9 theke. DSA track parallel cholbe. `(P)` mane LeetCode Premium. Company-wise round format 2026-er candidate report theke neya, tai recruiter-ke exact format jiggesh koro.

---

## 1. Kibhabe use korbe

- Protidin 2 ghonta:
  - **Mon-Fri:** DSA 70 min + CS Fundamentals/Design/Behavioral 50 min
  - **Saturday:** Timed problem (50 min) + lab/mock/practice (70 min)
  - **Sunday:** Review (60 min) + Behavioral (40 min) + next week plan (20 min)
- Protidin-er niche checkbox ache, kaj shesh hole `[x]` koro.
- **30-minute rule:** problem-e 30 min atke gele solution dekho, bujho, porer din nijer hate redo koro.
- **Spaced repetition:** atke jawa problem 3 din, 1 shoptaho, 1 mash pore redo (Section 6-er log).
- **Fundamentals-er niyom:** kono topic porle sathe sathe nijer vashay 5 line-e note likho ar 3ta interview question-er answer voice-e dao. Shudhu pora hole mone thake na.
- Din miss hole catch-up korar chesta koro na, porer din theke abar shuru koro; Sunday review-te miss topic ante paro.
- Saturday/Sunday swap korte paro.

**Resources (ekta kore pick koro):**

- DSA: NeetCode 150 + LeetCode
- SQL: LeetCode SQL 50, Postgres official docs, 'Use The Index, Luke' (indexing)
- OS: *Operating Systems: Three Easy Pieces* (OSTEP, free), Neso Academy/Gate Smashers video
- Networking: *Computer Networking: A Top-Down Approach* (Kurose), Beej's guide (socket), Wireshark
- Computer architecture: Computerphile/Ben Eater video, 'What every programmer should know about memory' summary
- Distributed systems: *Designing Data-Intensive Applications* (DDIA), MIT 6.824 lecture, raft.github.io
- System design/LLD: ByteByteGo/Hello Interview/Exponent, Refactoring Guru
- Behavioral: Amazon Leadership Principles official page
- Mock: Pramp, interviewing.io, bondhu/colleague

---

## 2. Phase map

| Week | Dates | DSA theme | Design / CS theme |
|---|---|---|---|
| Setup | 01-03 Jan | Big-O, recursion, setup | Estimation, story inventory |
| W1 | 04 Jan - 10 Jan | Arrays, Strings, HashMap/HashSet, Prefix idea | SQL + Relational DB design I |
| W2 | 11 Jan - 17 Jan | Two pointers, sliding window, prefix sum, Kadane | DB design patterns, indexing, transactions, DB internals |
| W3 | 18 Jan - 24 Jan | Stack, monotonic stack, queue, linked list | Computer Networking I |
| W4 | 25 Jan - 31 Jan | Binary search (index + on answer), sorting, intervals | Networking II + Operating Systems I |
| W5 | 01 Feb - 07 Feb | Binary tree DFS, BFS, tree recursion | Operating Systems II + Computer Architecture |
| W6 | 08 Feb - 14 Feb | BST, Trie, tree DP | OOP + Language depth + Architecture style |
| W7 | 15 Feb - 21 Feb | Heap/priority queue, top-K, two heaps, merge-K | Distributed Systems I |
| W8 | 22 Feb - 28 Feb | Graph traversal, grids, topological sort | Distributed Systems II |
| W9 | 01 Mar - 07 Mar | Union-Find, shortest path, MST | LLD I: OOP, SOLID, Creational/Structural patterns |
| W10 | 08 Mar - 14 Mar | Subsets, permutations, combinations, constraint search | LLD II: Behavioral patterns + LLD problems |
| W11 | 15 Mar - 21 Mar | 1D DP, knapsack intro, subsequence basics | LLD III + Concurrency |
| W12 | 22 Mar - 28 Mar | 2D DP, LCS/Edit distance, knapsack variants, stock series | HLD I: URL shortener, rate limiter, KV store |
| W13 | 29 Mar - 04 Apr | Greedy, bit manipulation, math/geometry, string, design problems | HLD II: Notification, News Feed, Chat |
| W14 | 05 Apr - 11 Apr | Hard + mixed pattern, no-hint solving | HLD III: Video, Storage, Crawler, Autocomplete |
| W15 | 12 Apr - 18 Apr | Weak-pattern second pass (new problems) | HLD IV: Uber, Maps, Payments, Flash sale, Ticketing |
| W16 | 19 Apr - 25 Apr | Mixed timed practice | HLD V: Metrics, Ad Aggregator, Scheduler, Collaboration, Search |
| W17 | 26 Apr - 02 May | Pattern revision, speed | HLD revision (timed redo) |
| W18 | 03 May - 09 May | Amazon-style coding (medium) + LLD | Leadership Principles stories + LLD |
| W19 | 10 May - 16 May | Hard graph/DP, follow-ups, optimal solution | Googleyness + large-scale design |
| W20 | 17 May - 23 May | Speed (2 problems per 45 min), Meta-tagged | Product design + AI-assisted coding practice |
| W21 | 24 May - 30 May | Weak-area deep dive | Language depth, resilience, culture |
| W22 | 31 May - 06 Jun | Full mock loops, light revision | Cheat-sheet revision |

---

## 3. Progress dashboard

- [ ] Setup days (Jan 1-3)
- [ ] Week 1: Arrays & Hashing | SQL + Relational DB design I
- [ ] Week 2: Two Pointers, Sliding Window, Prefix Sum | DB design patterns, indexing, transactions, DB internals
- [ ] Week 3: Stack, Queue, Linked List | Computer Networking I
- [ ] Week 4: Binary Search, Sorting, Intervals | Networking II + Operating Systems I
- [ ] Week 5: Trees (DFS/BFS) | Operating Systems II + Computer Architecture
- [ ] Week 6: BST, Trie, Tree Advanced | OOP + Language depth + Architecture style
- [ ] Week 7: Heap & Top-K | Distributed Systems I
- [ ] Week 8: Graphs I: BFS/DFS | Distributed Systems II
- [ ] Week 9: Graphs II: Union-Find, Dijkstra, MST | LLD I: OOP, SOLID, Creational/Structural patterns
- [ ] Week 10: Backtracking | LLD II: Behavioral patterns + LLD problems
- [ ] Week 11: Dynamic Programming I (1D) | LLD III + Concurrency
- [ ] Week 12: Dynamic Programming II (2D) & Strings | HLD I: URL shortener, rate limiter, KV store
- [ ] Week 13: Greedy, Bit, Math, Design Data Structures | HLD II: Notification, News Feed, Chat
- [ ] Week 14: Hard Problems & Mixed Practice | HLD III: Video, Storage, Crawler, Autocomplete
- [ ] Week 15: DSA Second Pass I | HLD IV: Uber, Maps, Payments, Flash sale, Ticketing
- [ ] Week 16: DSA Second Pass II | HLD V: Metrics, Ad Aggregator, Scheduler, Collaboration, Search
- [ ] Week 17: Revision by Pattern + Mock I
- [ ] Week 18: Company Focus: Amazon
- [ ] Week 19: Company Focus: Google
- [ ] Week 20: Company Focus: Meta (+ AI-assisted round)
- [ ] Week 21: Company Focus: Apple, Netflix + Weak Areas
- [ ] Week 22: Final Mocks & Taper

---

## 4. Daily plan

### Setup days

#### Day 1 - Fri, 01 Jan 2027 - Setup + Big-O
- [ ] **DSA (70 min):** Two Sum (1), Contains Duplicate (217), Valid Anagram (242) - sudhu warm-up, tool check korar jonno.
- [ ] **Design/Behavioral (50 min):** Setup: LeetCode account, GitHub repo (faang-prep) jekhane protita solution push korbe, notes tool (Notion/Obsidian). Language fix koro (Python ba TypeScript). Big-O: O(1), O(log n), O(n), O(n log n), O(n^2), O(2^n) - protitar ekta example likho.
- [ ] Problem log update korechi

#### Day 2 - Sat, 02 Jan 2027 - Recursion + estimation basics
- [ ] **DSA (70 min):** Fibonacci Number (509), Pow(x, n) (50), Reverse String (344), Climbing Stairs (70) - recursion tree ankho, time/space complexity bolo.
- [ ] **Design/Behavioral (50 min):** Back-of-envelope numbers mukhosto: latency numbers (RAM, SSD, network), 1 day = 86400 sec, 1M req/day ~ 12 QPS. 3ta estimation practice: Twitter QPS, YouTube storage, WhatsApp bandwidth.
- [ ] Problem log update korechi

#### Day 3 - Sun, 03 Jan 2027 - Review + story inventory
- [ ] **DSA (70 min):** Aager 7ta problem abar nijer moto kore likho (editor chhara), complexity bolo.
- [ ] **Design/Behavioral (50 min):** Behavioral: nijer 2 bochhor-er kaj theke 8-10ta achievement/project list koro (jemon Education ERP backend, sports data platform, marketplace). Protitar jonno: ki problem chilo, tumi ki korcho, result ki (number soho).
- [ ] Problem log update korechi

### Week 1 (04 Jan - 10 Jan): Arrays & Hashing | SQL + Relational DB design I

*DSA theme:* Arrays, Strings, HashMap/HashSet, Prefix idea  |  *Design/CS theme:* SQL + Relational DB design I

#### Day 4 - Mon, 04 Jan 2027
- [ ] **DSA (70 min):** Contains Duplicate (217), Valid Anagram (242), Two Sum (1), Group Anagrams (49). Pattern: frequency map, sorted key.
- [ ] **CS Fundamentals (50 min):** SQL refresh + joins. LeetCode SQL: Combine Two Tables (175), Employees Earning More Than Their Managers (181), Duplicate Emails (182), Customers Who Never Order (183), Rising Temperature (197), Delete Duplicate Emails (196). Inner/left/right/full/cross join-er difference nijer vashay bolo.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 5 - Tue, 05 Jan 2027
- [ ] **DSA (70 min):** Top K Frequent Elements (347), Product of Array Except Self (238), Encode and Decode Strings (271). Pattern: bucket sort, prefix/suffix product.
- [ ] **CS Fundamentals (50 min):** Subquery, correlated subquery, aggregates. LeetCode SQL: Second Highest Salary (176), Nth Highest Salary (177), Department Highest Salary (184), Department Top Three Salaries (185), Consecutive Numbers (180).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 6 - Wed, 06 Jan 2027
- [ ] **DSA (70 min):** Longest Consecutive Sequence (128), Valid Sudoku (36), Subarray Sum Equals K (560). Pattern: set lookup, prefix sum + hashmap.
- [ ] **CS Fundamentals (50 min):** Window functions: ROW_NUMBER, RANK, DENSE_RANK, LAG/LEAD, SUM() OVER, PARTITION BY. LeetCode SQL: Rank Scores (178), Exchange Seats (626), Trips and Users (262), Human Traffic of Stadium (601).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 7 - Thu, 07 Jan 2027
- [ ] **DSA (70 min):** Majority Element (169), Rotate Array (189), Set Matrix Zeroes (73), Spiral Matrix (54). Pattern: in-place array manipulation.
- [ ] **CS Fundamentals (50 min):** CTE, recursive CTE, UNION, CASE, NULL handling, date functions. LeetCode SQL: Game Play Analysis IV (550), Managers with at Least 5 Direct Reports (570), Monthly Transactions I (1193), Last Person to Fit in the Bus (1204).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 8 - Fri, 08 Jan 2027
- [ ] **DSA (70 min):** Isomorphic Strings (205), Word Pattern (290), First Unique Character (387), Ransom Note (383). Pattern: char mapping.
- [ ] **CS Fundamentals (50 min):** DB design: ER modeling, 1NF/2NF/3NF/BCNF, keys (natural vs surrogate), constraints, 1-N ar M-N relation, denormalization trade-off. E-commerce schema design koro (users, products, orders, payments, inventory) ar normalization check koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 9 - Sat, 09 Jan 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed (25 min each): Insert Delete GetRandom O(1) (380), Continuous Subarray Sum (523).
- [ ] **Lab/Mock (70 min):** Paper-e 3ta schema design koro: (1) Education ERP type (student, course, enrollment, fee), (2) library system, (3) ride sharing. Protitar ER diagram + CREATE TABLE likho, tarpor normalization nijei critique koro. 70 min.
- [ ] Feedback/learning likhechi

#### Day 10 - Sun, 10 Jan 2027 (Sunday: review)
- [ ] **Review (60 min):** Week 1-er jei problem atkechhe ba 30 min-er beshi legechhe segulo abar solve koro.
- [ ] **Behavioral (40 min):** STAR format shekho (Situation, Task, Action, Result). Story #1 likho: tomar sobcheye proud achievement.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 1 complete**

---

### Week 2 (11 Jan - 17 Jan): Two Pointers, Sliding Window, Prefix Sum | DB design patterns, indexing, transactions, DB internals

*DSA theme:* Two pointers, sliding window, prefix sum, Kadane  |  *Design/CS theme:* DB design patterns, indexing, transactions, DB internals

#### Day 11 - Mon, 11 Jan 2027
- [ ] **DSA (70 min):** Valid Palindrome (125), Two Sum II (167), 3Sum (15), Container With Most Water (11). Pattern: opposite-end two pointers.
- [ ] **CS Fundamentals (50 min):** Schema design patterns: multi-tenant (shared schema + tenant_id, schema per tenant, DB per tenant), soft delete, audit/history table, UUID vs bigserial, enum vs lookup table, money/timezone storage. Nijer ERP project-er schema-te apply koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 12 - Tue, 12 Jan 2027
- [ ] **DSA (70 min):** Trapping Rain Water (42), Move Zeroes (283), Remove Duplicates from Sorted Array (26), Sort Colors (75). Pattern: same-direction pointers, Dutch flag.
- [ ] **CS Fundamentals (50 min):** Indexing deep: B-tree structure, clustered vs non-clustered, composite index leftmost-prefix rule, partial/covering index, selectivity, GIN/GiST (Postgres). EXPLAIN ANALYZE porte shekho: seq scan vs index scan, nested loop vs hash join vs merge join.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 13 - Wed, 13 Jan 2027
- [ ] **DSA (70 min):** Best Time to Buy and Sell Stock (121), Longest Substring Without Repeating Characters (3), Longest Repeating Character Replacement (424). Pattern: variable window.
- [ ] **CS Fundamentals (50 min):** Query optimization: N+1 problem, keyset vs offset pagination, SELECT * er khoti, materialized view, table partitioning (range/list/hash), connection pooling (PgBouncer), slow query log.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 14 - Thu, 14 Jan 2027
- [ ] **DSA (70 min):** Permutation in String (567), Minimum Window Substring (76), Sliding Window Maximum (239). Pattern: fixed/variable window, monotonic deque.
- [ ] **CS Fundamentals (50 min):** Storage internals: page, heap file, WAL, checkpoint, crash recovery; B-tree vs LSM-tree (RocksDB, Cassandra), compaction, bloom filter. Ekta tulona table baniye rakho.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 15 - Fri, 15 Jan 2027
- [ ] **DSA (70 min):** Range Sum Query Immutable (303), Find Pivot Index (724), Maximum Subarray (53), Max Consecutive Ones III (1004). Pattern: prefix sum, Kadane.
- [ ] **CS Fundamentals (50 min):** Transactions: ACID, isolation levels ar anomaly table (dirty read, non-repeatable, phantom, write skew), MVCC in Postgres, SELECT FOR UPDATE, advisory lock, deadlock, optimistic vs pessimistic locking. psql-e 2 session khule 3ta anomaly demonstrate koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 16 - Sat, 16 Jan 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed: Fruit Into Baskets (904), Minimum Size Subarray Sum (209).
- [ ] **Lab/Mock (70 min):** Hands-on lab (70 min): Postgres-e generate_series diye 1M row load koro, ekta query index chhara ar index soho time koro, EXPLAIN ANALYZE-er output save koro. Tarpor 5ta question-er answer bolo: 'Query slow hole ki korbe?', 'Index add korle write-e ki hoy?', 'Offset pagination kenno slow?', 'Isolation level kokhon change korbe?', 'Soft delete-er problem ki?'
- [ ] Feedback/learning likhechi

#### Day 17 - Sun, 17 Jan 2027 (Sunday: review)
- [ ] **Review (60 min):** Sliding window template nijer moto likhe rakho (fixed ar variable duita). Weak problem redo.
- [ ] **Behavioral (40 min):** Story #2: tomar kono ekta failure/mistake ar tumi ki shikhle.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 2 complete**

---

### Week 3 (18 Jan - 24 Jan): Stack, Queue, Linked List | Computer Networking I

*DSA theme:* Stack, monotonic stack, queue, linked list  |  *Design/CS theme:* Computer Networking I

#### Day 18 - Mon, 18 Jan 2027
- [ ] **DSA (70 min):** Valid Parentheses (20), Min Stack (155), Evaluate Reverse Polish Notation (150), Generate Parentheses (22).
- [ ] **CS Fundamentals (50 min):** OSI vs TCP/IP model, kon layer-e ki hoy. IP address, subnet/CIDR, NAT, routing basics, ARP, port, socket. Subnetting-er 5ta example hate-kolome solve koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 19 - Tue, 19 Jan 2027
- [ ] **DSA (70 min):** Daily Temperatures (739), Next Greater Element I (496), Car Fleet (853), Largest Rectangle in Histogram (84). Pattern: monotonic stack.
- [ ] **CS Fundamentals (50 min):** TCP deep: 3-way handshake, 4-way close, sequence/ack, flow control (window), congestion control (slow start, AIMD), retransmission, TIME_WAIT, head-of-line blocking. UDP use case, QUIC intro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 20 - Wed, 20 Jan 2027
- [ ] **DSA (70 min):** Reverse Linked List (206), Merge Two Sorted Lists (21), Linked List Cycle (141), Middle of the Linked List (876). Pattern: fast-slow pointer.
- [ ] **CS Fundamentals (50 min):** DNS deep: recursive vs iterative resolution, record type (A, AAAA, CNAME, MX, TXT, NS), TTL, GeoDNS, anycast, DNS-based load balancing. Lab: dig +trace google.com.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 21 - Thu, 21 Jan 2027
- [ ] **DSA (70 min):** Remove Nth Node From End (19), Reorder List (143), Add Two Numbers (2), Copy List with Random Pointer (138).
- [ ] **CS Fundamentals (50 min):** HTTP: method, header (Cache-Control, ETag, CORS), cookie, keep-alive, HTTP/1.1 vs 2 (multiplexing) vs 3 (QUIC), status code. REST vs gRPC (protobuf, streaming).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 22 - Fri, 22 Jan 2027
- [ ] **DSA (70 min):** LRU Cache (146), Find the Duplicate Number (287), Implement Queue using Stacks (232), Merge k Sorted Lists (23) - sudhu approach bujho.
- [ ] **CS Fundamentals (50 min):** TLS/HTTPS: handshake, certificate chain, CA, symmetric vs asymmetric, HSTS, mTLS. Web security: CORS, CSRF, XSS, SQL injection, SSRF (OWASP top 10 overview).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 23 - Sat, 23 Jan 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed: Decode String (394), Basic Calculator II (227).
- [ ] **Lab/Mock (70 min):** Lab (70 min): curl -v diye ekta HTTPS request dekho, Wireshark/tcpdump diye capture koro (DNS + TCP + TLS). Tarpor 'Browser-e google.com type korle ki ki hoy' full answer 10 minute voice-e bolo ar record koro.
- [ ] Feedback/learning likhechi

#### Day 24 - Sun, 24 Jan 2027 (Sunday: review)
- [ ] **Review (60 min):** Linked list pointer problem gulo abar dry-run koro (kagoje).
- [ ] **Behavioral (40 min):** Story #3: ownership - tumi nijer responsibility-r baire giye ekta kaj korechho.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 3 complete**

---

### Week 4 (25 Jan - 31 Jan): Binary Search, Sorting, Intervals | Networking II + Operating Systems I

*DSA theme:* Binary search (index + on answer), sorting, intervals  |  *Design/CS theme:* Networking II + Operating Systems I

#### Day 25 - Mon, 25 Jan 2027
- [ ] **DSA (70 min):** Binary Search (704), Search Insert Position (35), Search a 2D Matrix (74), Koko Eating Bananas (875).
- [ ] **CS Fundamentals (50 min):** Real-time communication: WebSocket, SSE, long polling, WebRTC overview. Load balancer L4 vs L7 deep, reverse proxy, health check, connection draining. Socket API (listen/accept), epoll ar Node event loop-er shomporko.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 26 - Tue, 26 Jan 2027
- [ ] **DSA (70 min):** Find Minimum in Rotated Sorted Array (153), Search in Rotated Sorted Array (33), Time Based Key-Value Store (981), Find Peak Element (162).
- [ ] **CS Fundamentals (50 min):** Network performance ar reliability: latency vs bandwidth, RTT, compression, HTTP caching, connection pooling, timeout/retry, packet loss, network partition. VPC, subnet, security group, firewall, VPN basics.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 27 - Wed, 27 Jan 2027
- [ ] **DSA (70 min):** Capacity To Ship Packages (1011), Split Array Largest Sum (410), Median of Two Sorted Arrays (4, hard). Pattern: binary search on answer.
- [ ] **CS Fundamentals (50 min):** OS: process vs thread, process state, context switch cost, PCB, fork/exec, IPC (pipe, shared memory, socket, message queue), system call, user vs kernel mode.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 28 - Thu, 28 Jan 2027
- [ ] **DSA (70 min):** Sort an Array (912, merge sort + quick sort nijer hate), Kth Largest Element (215, quickselect), Merge Intervals (56).
- [ ] **CS Fundamentals (50 min):** CPU scheduling: FCFS, SJF, Round Robin, Priority, MLFQ, Linux CFS overview. Preemption, starvation. 3ta example-e average waiting time/turnaround time calculate koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 29 - Fri, 29 Jan 2027
- [ ] **DSA (70 min):** Insert Interval (57), Non-overlapping Intervals (435), Meeting Rooms II (253, P), Car Pooling (1094). Pattern: sort by start, sweep line.
- [ ] **CS Fundamentals (50 min):** Synchronization: race condition, critical section, mutex, semaphore, monitor, spinlock, condition variable. Producer-consumer, readers-writers, dining philosophers. Deadlock: 4 condition, prevention, avoidance (Banker's), detection. Producer-consumer nijer language-e code koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 30 - Sat, 30 Jan 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed: Single Element in a Sorted Array (540), Minimum Number of Arrows to Burst Balloons (452).
- [ ] **Lab/Mock (70 min):** Mini-project (70 min): ekta TCP echo server likho (Node ba Python), 100 concurrent client diye test koro. Tarpor 15ta networking + OS interview question-er answer voice-e dao.
- [ ] Feedback/learning likhechi

#### Day 31 - Sun, 31 Jan 2027 (Sunday: review)
- [ ] **Review (60 min):** Binary search 3 template (exact, lower bound, on answer) likhe rakho.
- [ ] **Behavioral (40 min):** Story #4: tight deadline/pressure-e delivery.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 4 complete**

---

### Week 5 (01 Feb - 07 Feb): Trees (DFS/BFS) | Operating Systems II + Computer Architecture

*DSA theme:* Binary tree DFS, BFS, tree recursion  |  *Design/CS theme:* Operating Systems II + Computer Architecture

#### Day 32 - Mon, 01 Feb 2027
- [ ] **DSA (70 min):** Invert Binary Tree (226), Maximum Depth (104), Same Tree (100), Subtree of Another Tree (572), Diameter of Binary Tree (543).
- [ ] **CS Fundamentals (50 min):** Memory management: address space, stack vs heap, paging, segmentation, page table, TLB, virtual memory, page fault, demand paging.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 33 - Tue, 02 Feb 2027
- [ ] **DSA (70 min):** Binary Tree Level Order Traversal (102), Right Side View (199), Zigzag Level Order (103), Cousins in Binary Tree (993). Pattern: BFS with level size.
- [ ] **CS Fundamentals (50 min):** Page replacement: FIFO, LRU, Optimal, Clock; thrashing; fragmentation (internal/external), malloc basics, memory-mapped file, swap. Garbage collection overview (mark-sweep, generational) - JS/Java/Python-e kibhabe kaj kore.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 34 - Wed, 03 Feb 2027
- [ ] **DSA (70 min):** Balanced Binary Tree (110), Lowest Common Ancestor (236), Path Sum (112), Path Sum II (113), Binary Tree Maximum Path Sum (124, hard).
- [ ] **CS Fundamentals (50 min):** File system ar I/O: inode, directory, journaling, page cache, blocking vs non-blocking vs async I/O, epoll/io_uring, zero-copy (sendfile). Node.js event loop (libuv) deep dive.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 35 - Thu, 04 Feb 2027
- [ ] **DSA (70 min):** Count Good Nodes (1448), Construct Binary Tree from Preorder and Inorder (105), Flatten Binary Tree to Linked List (114), Sum Root to Leaf Numbers (129).
- [ ] **CS Fundamentals (50 min):** Computer architecture I: CPU components (ALU, register, control unit), fetch-decode-execute, pipelining, hazard, branch prediction, RISC vs CISC, core/thread/hyperthreading, clock speed.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 36 - Fri, 05 Feb 2027
- [ ] **DSA (70 min):** Serialize and Deserialize Binary Tree (297), Vertical Order Traversal (987), Binary Tree Paths (257).
- [ ] **CS Fundamentals (50 min):** Memory hierarchy: register, L1/L2/L3 cache, RAM, SSD, HDD, network latency. Cache line, spatial/temporal locality, cache coherence (MESI), false sharing, NUMA. Kenno array traversal linked list-er cheye fast bolo.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 37 - Sat, 06 Feb 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed: House Robber III (337), Populating Next Right Pointers (116).
- [ ] **Lab/Mock (70 min):** Concurrency model comparison (70 min): threads vs process vs event loop vs coroutine. Node-er single thread kibhabe 10k request handle kore, kon operation event loop block kore, Python GIL ki. 'Amar backend 10k concurrent request kibhabe handle kore' ei topic-e 1 page note likho, tarpor 10 OS/architecture question-er answer dao.
- [ ] Feedback/learning likhechi

#### Day 38 - Sun, 07 Feb 2027 (Sunday: review)
- [ ] **Review (60 min):** Tree recursion template: return value vs global variable - duita style-e 3ta problem redo koro.
- [ ] **Behavioral (40 min):** Story #5: tumi kaoke mentor korechho ba team-ke lead korechho.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 5 complete**

---

### Week 6 (08 Feb - 14 Feb): BST, Trie, Tree Advanced | OOP + Language depth + Architecture style

*DSA theme:* BST, Trie, tree DP  |  *Design/CS theme:* OOP + Language depth + Architecture style

#### Day 39 - Mon, 08 Feb 2027
- [ ] **DSA (70 min):** Validate BST (98), Kth Smallest Element in a BST (230), LCA of a BST (235), Insert into a BST (701).
- [ ] **CS Fundamentals (50 min):** OOP deep: class/object, 4 pillar real example soho, abstract class vs interface, overloading vs overriding, static, immutability, equals/hashCode, shallow vs deep copy. 15ta OOP interview question-er answer likho.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 40 - Tue, 09 Feb 2027
- [ ] **DSA (70 min):** Delete Node in a BST (450), Convert Sorted Array to BST (108), Recover Binary Search Tree (99), BST Iterator (173).
- [ ] **CS Fundamentals (50 min):** Polymorphism (compile-time vs runtime), dynamic dispatch/vtable, diamond problem, fragile base class, composition vs inheritance, Dependency Injection ar IoC (NestJS-er DI container kibhabe kaj kore), coupling/cohesion, Law of Demeter.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 41 - Wed, 10 Feb 2027
- [ ] **DSA (70 min):** Implement Trie (208), Design Add and Search Words (211), Word Search II (212). Pattern: trie + backtracking.
- [ ] **CS Fundamentals (50 min):** Language depth (tomar main language): closure, prototype chain, event loop, promise/async-await, memory leak, generics/type system (TypeScript) ba generator/decorator/GIL (Python). 10ta quick-fire answer likho.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 42 - Thu, 11 Feb 2027
- [ ] **DSA (70 min):** Binary Tree Cameras (968), Longest Univalue Path (687), Count Complete Tree Nodes (222). Pattern: tree DP, postorder.
- [ ] **CS Fundamentals (50 min):** Architecture style: layered, clean/hexagonal architecture, DDD (entity, value object, aggregate, repository), CQRS intro. Tomar DDD-based backend-er sathe mel kore explain koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 43 - Fri, 12 Feb 2027
- [ ] **DSA (70 min):** Revision day: checklist theke 5ta weak problem (Week 1-5) abar solve koro, timer diye.
- [ ] **CS Fundamentals (50 min):** Testing ar code quality: unit/integration/e2e, mock vs stub vs fake, test pyramid, TDD, testable design, error handling, logging. Ekta real function-er jonno test case design koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 44 - Sat, 13 Feb 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed: Lowest Common Ancestor of Deepest Leaves (1123), Maximum Width of Binary Tree (662).
- [ ] **Lab/Mock (70 min):** OOP rapid-fire mock (70 min): 20 question 2 min-e answer. Tarpor nijer real project-er ekta code snippet SOLID follow kore refactor koro, before/after note koro.
- [ ] Feedback/learning likhechi

#### Day 45 - Sun, 14 Feb 2027 (Sunday: review)
- [ ] **Review (60 min):** Trie nijer hate scratch theke likho (insert/search/startsWith) 10 min-e.
- [ ] **Behavioral (40 min):** Story #6: manager/senior-er sathe disagreement ar tumi kibhabe handle korle.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 6 complete**

---

### Week 7 (15 Feb - 21 Feb): Heap & Top-K | Distributed Systems I

*DSA theme:* Heap/priority queue, top-K, two heaps, merge-K  |  *Design/CS theme:* Distributed Systems I

#### Day 46 - Mon, 15 Feb 2027
- [ ] **DSA (70 min):** Kth Largest Element in a Stream (703), Last Stone Weight (1046), K Closest Points to Origin (973), Top K Frequent Words (692).
- [ ] **CS Fundamentals (50 min):** Kenno distributed system, 8 fallacies of distributed computing, failure models (crash, omission, byzantine), partial failure, network partition. Latency vs availability trade-off.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 47 - Tue, 16 Feb 2027
- [ ] **DSA (70 min):** Task Scheduler (621), Reorganize String (767), Find K Pairs with Smallest Sums (373).
- [ ] **CS Fundamentals (50 min):** Time ar ordering: physical clock, NTP, clock skew, Lamport timestamp, vector clock, happens-before, hybrid logical clock, TrueTime overview. Vector clock-er ekta example hate-kolome koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 48 - Wed, 17 Feb 2027
- [ ] **DSA (70 min):** Find Median from Data Stream (295), Sliding Window Median (480), IPO (502). Pattern: two heaps.
- [ ] **CS Fundamentals (50 min):** Replication deep: single-leader (sync/async/semi-sync), multi-leader (conflict resolution, LWW, CRDT), leaderless (Dynamo style: quorum, read repair, hinted handoff, Merkle tree anti-entropy).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 49 - Thu, 18 Feb 2027
- [ ] **DSA (70 min):** Merge k Sorted Lists (23), Smallest Range Covering Elements from K Lists (632), Ugly Number II (264).
- [ ] **CS Fundamentals (50 min):** Consistency models: linearizability, sequential, causal, eventual, read-your-writes, monotonic reads. CAP/PACELC-ke Postgres, Cassandra, DynamoDB, Spanner-er example diye explain koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 50 - Fri, 19 Feb 2027
- [ ] **DSA (70 min):** Design Twitter (355), Maximum Performance of a Team (1383), Meeting Rooms II heap solution abar.
- [ ] **CS Fundamentals (50 min):** Partitioning: key-range vs hash, consistent hashing, rebalancing, secondary index (local vs global), hot spot, request routing. Consistent hashing-er chhoto simulation code koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 51 - Sat, 20 Feb 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed: Kth Smallest Element in a Sorted Matrix (378), Top K Frequent Elements heap solution.
- [ ] **Lab/Mock (70 min):** Reading (70 min): Dynamo paper-er summary (ba DDIA Ch 5-6) pore 1 page note likho. Tarpor 10ta distributed systems question-er answer bolo (CAP kenno, quorum kenno, eventual consistency kokhon theek).
- [ ] Feedback/learning likhechi

#### Day 52 - Sun, 21 Feb 2027 (Sunday: review)
- [ ] **Review (60 min):** Heap-er built-in vs nijer implementation: min-heap scratch theke likho.
- [ ] **Behavioral (40 min):** Story #7: tomar kaj-er measurable impact (number/percentage soho).
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 7 complete**

---

### Week 8 (22 Feb - 28 Feb): Graphs I: BFS/DFS | Distributed Systems II

*DSA theme:* Graph traversal, grids, topological sort  |  *Design/CS theme:* Distributed Systems II

#### Day 53 - Mon, 22 Feb 2027
- [ ] **DSA (70 min):** Number of Islands (200), Max Area of Island (695), Clone Graph (133), Flood Fill (733).
- [ ] **CS Fundamentals (50 min):** Consensus: kenno lage, Paxos intuition, Raft detail (leader election, log replication, safety), etcd/ZooKeeper. raft.github.io visualization-e simulate koro ar nijer vashay Raft explain koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 54 - Tue, 23 Feb 2027
- [ ] **DSA (70 min):** Pacific Atlantic Water Flow (417), Surrounded Regions (130), Rotting Oranges (994), 01 Matrix (542). Pattern: multi-source BFS.
- [ ] **CS Fundamentals (50 min):** Distributed transaction: 2PC, 3PC, saga, TCC, outbox pattern, idempotency, 'exactly-once' myth. Spanner/Percolator overview.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 55 - Wed, 24 Feb 2027
- [ ] **DSA (70 min):** Word Ladder (127), Open the Lock (752), Shortest Path in Binary Matrix (1091), Snakes and Ladders (909).
- [ ] **CS Fundamentals (50 min):** Coordination: heartbeat, failure detector, gossip protocol, leader election, distributed lock (Redlock debate, fencing token), lease.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 56 - Thu, 25 Feb 2027
- [ ] **DSA (70 min):** Course Schedule (207), Course Schedule II (210), Is Graph Bipartite (785), Find Eventual Safe States (802). Pattern: topological sort, cycle detection.
- [ ] **CS Fundamentals (50 min):** Messaging ar streaming internals: Kafka log, partition, ISR, idempotent producer, transaction; batch vs stream (MapReduce, Spark, Flink); lambda vs kappa architecture.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 57 - Fri, 26 Feb 2027
- [ ] **DSA (70 min):** Number of Provinces (547), Keys and Rooms (841), Minimum Height Trees (310).
- [ ] **CS Fundamentals (50 min):** Reliability patterns: retry + backoff + jitter, timeout, circuit breaker, bulkhead, rate limiting, load shedding, backpressure, graceful degradation, chaos engineering, SLO/error budget, capacity planning.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 58 - Sat, 27 Feb 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed: Evaluate Division (399), Shortest Bridge (934).
- [ ] **Lab/Mock (70 min):** Capstone (70 min): 'Distributed Key-Value Store' design koro (partitioning, replication, consensus, failure handling) 45 min-e, tarpor 25 min self-review. DDIA-r Ch 7, 8, 9 pora baki thakle shesh koro.
- [ ] Feedback/learning likhechi

#### Day 59 - Sun, 28 Feb 2027 (Sunday: review)
- [ ] **Review (60 min):** Graph representation (adjacency list) ar BFS/DFS template nijer moto likhe rakho.
- [ ] **Behavioral (40 min):** Story #8: ambiguous requirement/unclear problem-e tumi ki korle.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 8 complete**

---

### Week 9 (01 Mar - 07 Mar): Graphs II: Union-Find, Dijkstra, MST | LLD I: OOP, SOLID, Creational/Structural patterns

*DSA theme:* Union-Find, shortest path, MST  |  *Design/CS theme:* LLD I: OOP, SOLID, Creational/Structural patterns

#### Day 60 - Mon, 01 Mar 2027
- [ ] **DSA (70 min):** Course Schedule IV (1462), Reconstruct Itinerary (332), Alien Dictionary (269, P) ba equivalent topo problem.
- [ ] **Design (50 min):** OOP: encapsulation, abstraction, inheritance, polymorphism, composition over inheritance. SOLID: S ar O (code example soho).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 61 - Tue, 02 Mar 2027
- [ ] **DSA (70 min):** Redundant Connection (684), Accounts Merge (721), Number of Connected Components (323, P). Pattern: DSU with path compression + rank.
- [ ] **Design (50 min):** SOLID: L, I, D. Ekta kharap likha payment processor class SOLID follow kore refactor koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 62 - Wed, 03 Mar 2027
- [ ] **DSA (70 min):** Network Delay Time (743), Path With Minimum Effort (1631), Cheapest Flights Within K Stops (787). Pattern: Dijkstra, Bellman-Ford.
- [ ] **Design (50 min):** UML: class diagram (association, aggregation, composition), sequence diagram. 2ta system-er jonno ankho.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 63 - Thu, 04 Mar 2027
- [ ] **DSA (70 min):** Swim in Rising Water (778), Min Cost to Connect All Points (1584, Prim/Kruskal), Find the City (1334, Floyd-Warshall).
- [ ] **Design (50 min):** Creational patterns: Singleton, Factory, Abstract Factory, Builder, Prototype - protitar code example.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 64 - Fri, 05 Mar 2027
- [ ] **DSA (70 min):** Critical Connections in a Network (1192), Bus Routes (815), Possible Bipartition (886).
- [ ] **Design (50 min):** Structural patterns: Adapter, Decorator, Facade, Proxy, Composite - real example soho.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 65 - Sat, 06 Mar 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed: Shortest Path Visiting All Nodes (847), Most Stones Removed (947).
- [ ] **Lab/Mock (70 min):** LLD mock (40 min): 'Extensible Logger library' - requirement, class diagram, code.
- [ ] Feedback/learning likhechi

#### Day 66 - Sun, 07 Mar 2027 (Sunday: review)
- [ ] **Review (60 min):** DSU ar Dijkstra template scratch theke likho.
- [ ] **Behavioral (40 min):** 'Tell me about yourself' 2-minute version likho ar mukhosto koro.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 9 complete**

---

### Week 10 (08 Mar - 14 Mar): Backtracking | LLD II: Behavioral patterns + LLD problems

*DSA theme:* Subsets, permutations, combinations, constraint search  |  *Design/CS theme:* LLD II: Behavioral patterns + LLD problems

#### Day 67 - Mon, 08 Mar 2027
- [ ] **DSA (70 min):** Subsets (78), Subsets II (90), Combination Sum (39), Combination Sum II (40). Pattern: choose/explore/unchoose, duplicate skip.
- [ ] **Design (50 min):** Behavioral patterns: Strategy, Observer, Command, State, Template Method, Chain of Responsibility.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 68 - Tue, 09 Mar 2027
- [ ] **DSA (70 min):** Permutations (46), Permutations II (47), Letter Combinations of a Phone Number (17), Palindrome Partitioning (131).
- [ ] **Design (50 min):** LLD: Parking Lot - requirement clarify, class list, patterns, full code.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 69 - Wed, 10 Mar 2027
- [ ] **DSA (70 min):** Word Search (79), N-Queens (51), Sudoku Solver (37), Restore IP Addresses (93).
- [ ] **Design (50 min):** LLD: LRU + LFU Cache design, thread-safety niye alochona.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 70 - Thu, 11 Mar 2027
- [ ] **DSA (70 min):** Partition to K Equal Sum Subsets (698), Matchsticks to Square (473), Expression Add Operators (282).
- [ ] **Design (50 min):** LLD: Elevator system - state machine, scheduling strategy.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 71 - Fri, 12 Mar 2027
- [ ] **DSA (70 min):** Beautiful Arrangement (526), Combination Sum III (216) + checklist-er weak 3ta problem.
- [ ] **Design (50 min):** LLD: Vending Machine (State pattern), Tic-Tac-Toe/Chess (extensibility).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 72 - Sat, 13 Mar 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed: 2ta random backtracking medium (list theke), recursion tree ankho.
- [ ] **Lab/Mock (70 min):** LLD mock (45 min): 'Library Management System'.
- [ ] Feedback/learning likhechi

#### Day 73 - Sun, 14 Mar 2027 (Sunday: review)
- [ ] **Review (60 min):** Backtracking template ar duplicate-handling trick likho.
- [ ] **Behavioral (40 min):** 'Why this company?' - Google, Amazon, Meta-r jonno alada 3ta answer.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 10 complete**

---

### Week 11 (15 Mar - 21 Mar): Dynamic Programming I (1D) | LLD III + Concurrency

*DSA theme:* 1D DP, knapsack intro, subsequence basics  |  *Design/CS theme:* LLD III + Concurrency

#### Day 74 - Mon, 15 Mar 2027
- [ ] **DSA (70 min):** Climbing Stairs (70), Min Cost Climbing Stairs (746), House Robber (198), House Robber II (213). DP steps: state, transition, base case.
- [ ] **Design (50 min):** LLD: Splitwise - expense split, balance simplification algorithm.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 75 - Tue, 16 Mar 2027
- [ ] **DSA (70 min):** Longest Palindromic Substring (5), Palindromic Substrings (647), Decode Ways (91), Coin Change (322).
- [ ] **Design (50 min):** LLD: BookMyShow/ticket booking - seat locking, concurrency, payment timeout.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 76 - Wed, 17 Mar 2027
- [ ] **DSA (70 min):** Maximum Product Subarray (152), Word Break (139), Longest Increasing Subsequence (300), Partition Equal Subset Sum (416).
- [ ] **Design (50 min):** LLD: Rate limiter classes (token bucket, sliding window) ar ATM machine.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 77 - Thu, 18 Mar 2027
- [ ] **DSA (70 min):** Coin Change II (518), Target Sum (494), Perfect Squares (279), Jump Game (55), Jump Game II (45).
- [ ] **Design (50 min):** Concurrency basics: thread-safety, lock, mutex, producer-consumer, race condition. Node (async) ar Java/Python-e kibhabe handle hoy.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 78 - Fri, 19 Mar 2027
- [ ] **DSA (70 min):** Maximum Sum Circular Subarray (918), Delete and Earn (740), Number of Longest Increasing Subsequence (673).
- [ ] **Design (50 min):** LLD: in-memory pub/sub notification system. Shob LLD design-er checklist revise koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 79 - Sat, 20 Mar 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed: Best Time to Buy and Sell Stock with Cooldown (309), Triangle (120).
- [ ] **Lab/Mock (70 min):** LLD mock: list theke random 1ta (Parking/Elevator/Splitwise) - 45 min, bole bole.
- [ ] Feedback/learning likhechi

#### Day 80 - Sun, 21 Mar 2027 (Sunday: review)
- [ ] **Review (60 min):** Prottek DP problem-er jonno recurrence likhe note koro (code na, shudhu formula).
- [ ] **Behavioral (40 min):** Story bank: ekta single doc-e shob 8 story STAR format-e rakho, weak gulo fix koro.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 11 complete**

---

### Week 12 (22 Mar - 28 Mar): Dynamic Programming II (2D) & Strings | HLD I: URL shortener, rate limiter, KV store

*DSA theme:* 2D DP, LCS/Edit distance, knapsack variants, stock series  |  *Design/CS theme:* HLD I: URL shortener, rate limiter, KV store

#### Day 81 - Mon, 22 Mar 2027
- [ ] **DSA (70 min):** Unique Paths (62), Unique Paths II (63), Minimum Path Sum (64), Triangle (120).
- [ ] **Design (50 min):** HLD framework: requirement -> estimation -> API -> schema -> high-level -> deep dive -> bottleneck. Design URL Shortener (base62, counter vs hash, cache, analytics).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 82 - Tue, 23 Mar 2027
- [ ] **DSA (70 min):** Longest Common Subsequence (1143), Edit Distance (72), Distinct Subsequences (115), Interleaving String (97).
- [ ] **Design (50 min):** Design Rate Limiter: token bucket, sliding window log/counter, Redis + Lua, distributed setup.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 83 - Wed, 24 Mar 2027
- [ ] **DSA (70 min):** Last Stone Weight II (1049), Ones and Zeroes (474), Maximal Square (221).
- [ ] **Design (50 min):** Design Key-Value Store (Dynamo style): partitioning, replication, vector clock, gossip, quorum.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 84 - Thu, 25 Mar 2027
- [ ] **DSA (70 min):** Regular Expression Matching (10), Wildcard Matching (44), Burst Balloons (312), Longest Palindromic Subsequence (516).
- [ ] **Design (50 min):** Design Unique ID Generator (Snowflake, UUID, ticket server) + Pastebin.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 85 - Fri, 26 Mar 2027
- [ ] **DSA (70 min):** Best Time to Buy and Sell Stock III (123), IV (188), with Transaction Fee (714), Dungeon Game (174).
- [ ] **Design (50 min):** URL shortener ar rate limiter shuru theke abar design koro, 30 min timer diye, voice-e.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 86 - Sat, 27 Mar 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed: Longest Increasing Path in a Matrix (329), Minimum ASCII Delete Sum (712).
- [ ] **Lab/Mock (70 min):** HLD mock: Pastebin ba Bitly (45 min), nijer voice record koro, pore suno.
- [ ] Feedback/learning likhechi

#### Day 87 - Sun, 28 Mar 2027 (Sunday: review)
- [ ] **Review (60 min):** DP problem-ke 4 category-te sajao: 1D, grid, string, knapsack. Weak category identify koro.
- [ ] **Behavioral (40 min):** Questions to ask the interviewer: 5ta valo question baniye rakho.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 12 complete**

---

### Week 13 (29 Mar - 04 Apr): Greedy, Bit, Math, Design Data Structures | HLD II: Notification, News Feed, Chat

*DSA theme:* Greedy, bit manipulation, math/geometry, string, design problems  |  *Design/CS theme:* HLD II: Notification, News Feed, Chat

#### Day 88 - Mon, 29 Mar 2027
- [ ] **DSA (70 min):** Gas Station (134), Hand of Straights (846), Merge Triplets (1899), Partition Labels (763), Valid Parenthesis String (678).
- [ ] **Design (50 min):** Design Notification System: push/SMS/email, provider failover, priority, dedupe, template, retry.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 89 - Tue, 30 Mar 2027
- [ ] **DSA (70 min):** Single Number (136), Number of 1 Bits (191), Counting Bits (338), Reverse Bits (190), Missing Number (268), Sum of Two Integers (371).
- [ ] **Design (50 min):** Design News Feed: fan-out on write vs read, hybrid for celebrity, ranking, cache.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 90 - Wed, 31 Mar 2027
- [ ] **DSA (70 min):** Rotate Image (48), Happy Number (202), Pow(x, n) (50), Multiply Strings (43), Detect Squares (2013).
- [ ] **Design (50 min):** Design Chat System: WebSocket, message storage, delivery/read receipt, presence, group chat.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 91 - Thu, 01 Apr 2027
- [ ] **DSA (70 min):** Longest Common Prefix (14), String to Integer (8), Zigzag Conversion (6), Find the Index of First Occurrence (28, KMP), Text Justification (68).
- [ ] **Design (50 min):** WhatsApp deeper: offline sync, media upload, E2EE overview, message ordering.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 92 - Fri, 02 Apr 2027
- [ ] **DSA (70 min):** Design HashMap (706), Design Browser History (1472), LFU Cache (460), Design Underground System (1396), Insert Delete GetRandom (380) redo.
- [ ] **Design (50 min):** Feed ar chat design abar diagram kore explain koro (30 min each, timer).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 93 - Sat, 03 Apr 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed: Reverse Integer (7), Spiral Matrix II (59), + 1ta random medium.
- [ ] **Lab/Mock (70 min):** HLD mock: Chat system (45 min).
- [ ] Feedback/learning likhechi

#### Day 94 - Sun, 04 Apr 2027 (Sunday: review)
- [ ] **Review (60 min):** Greedy: kokhon greedy kaj kore ar kokhon DP lage - 3ta example diye note koro.
- [ ] **Behavioral (40 min):** Behavioral stories refine koro: protita-e measurable result add koro.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 13 complete**

---

### Week 14 (05 Apr - 11 Apr): Hard Problems & Mixed Practice | HLD III: Video, Storage, Crawler, Autocomplete

*DSA theme:* Hard + mixed pattern, no-hint solving  |  *Design/CS theme:* HLD III: Video, Storage, Crawler, Autocomplete

#### Day 95 - Mon, 05 Apr 2027
- [ ] **DSA (70 min):** Longest Valid Parentheses (32), First Missing Positive (41), Maximal Rectangle (85).
- [ ] **Design (50 min):** Design YouTube/Netflix: upload, transcoding pipeline, adaptive bitrate (HLS/DASH), CDN, storage tiers.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 96 - Tue, 06 Apr 2027
- [ ] **DSA (70 min):** Shortest Path in a Grid with Obstacles Elimination (1293), Palindrome Pairs (336), Basic Calculator (224).
- [ ] **Design (50 min):** Video streaming deep dive: CDN placement, view counter, recommendation pipeline overview.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 97 - Wed, 07 Apr 2027
- [ ] **DSA (70 min):** The Skyline Problem (218), Max Points on a Line (149), Reverse Pairs (493).
- [ ] **Design (50 min):** Design Dropbox/Google Drive: chunking, dedup, sync, metadata DB, conflict resolution.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 98 - Thu, 08 Apr 2027
- [ ] **DSA (70 min):** Valid Palindrome II (680), Minimum Remove to Make Valid Parentheses (1249), Random Pick with Weight (528), Nested List Weight Sum (339, P).
- [ ] **Design (50 min):** Design Web Crawler: URL frontier, politeness, dedupe (bloom filter), distributed crawling.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 99 - Fri, 09 Apr 2027
- [ ] **DSA (70 min):** Search Suggestions System (1268), Word Ladder II (126), Critical Connections redo.
- [ ] **Design (50 min):** Design Search Autocomplete: trie, top-K, offline aggregation, caching.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 100 - Sat, 10 Apr 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed (70 min): 2ta random hard, hint chhara.
- [ ] **Lab/Mock (70 min):** HLD mock: YouTube/Netflix (45 min).
- [ ] Feedback/learning likhechi

#### Day 101 - Sun, 11 Apr 2027 (Sunday: review)
- [ ] **Review (60 min):** Hard problem-e atke gele ki shekhle? Note koro (pattern miss, edge case, complexity).
- [ ] **Behavioral (40 min):** Sob HLD design-er ekta 1-page cheat sheet baniye rakho.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 14 complete**

---

### Week 15 (12 Apr - 18 Apr): DSA Second Pass I | HLD IV: Uber, Maps, Payments, Flash sale, Ticketing

*DSA theme:* Weak-pattern second pass (new problems)  |  *Design/CS theme:* HLD IV: Uber, Maps, Payments, Flash sale, Ticketing

#### Day 102 - Mon, 12 Apr 2027
- [ ] **DSA (70 min):** Find All Anagrams in a String (438), Subarray Product Less Than K (713), Count Number of Nice Subarrays (1248), Longest Substring with At Most K Distinct Characters (340, P).
- [ ] **Design (50 min):** Design Uber/Lyft: geohash/quadtree/S2, driver matching, location update via WebSocket.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 103 - Tue, 13 Apr 2027
- [ ] **DSA (70 min):** Palindrome Linked List (234), Intersection of Two Linked Lists (160), Sort List (148), Reverse Nodes in k-Group (25), Remove K Digits (402).
- [ ] **Design (50 min):** Design Nearby Places (Yelp)/Google Maps basics: proximity search, tile serving, ETA.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 104 - Wed, 14 Apr 2027
- [ ] **DSA (70 min):** Binary Tree Inorder Traversal iterative (94), Delete Nodes and Return Forest (1110), All Nodes Distance K in Binary Tree (863), Construct BST from Preorder (1008).
- [ ] **Design (50 min):** Design Payment System: idempotency, double-entry ledger, reconciliation, PSP webhook (tomar e-commerce/backend experience kaje lagbe).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 105 - Thu, 15 Apr 2027
- [ ] **DSA (70 min):** Number of Islands II (305, P), Walls and Gates (286, P), Cheapest Flights Within K Stops redo, Is Graph Bipartite redo, Kth Smallest Element in a Sorted Matrix redo.
- [ ] **Design (50 min):** Design E-commerce Flash Sale: inventory, oversell prevention, queue, cache, rate limit.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 106 - Fri, 16 Apr 2027
- [ ] **DSA (70 min):** Maximum Length of Pair Chain (646), Minimum Cost For Tickets (983), Arithmetic Slices (413), Out of Boundary Paths (576), Knight Probability in Chessboard (688).
- [ ] **Design (50 min):** Design Ticket Booking: seat reservation, TTL lock, concurrency, double booking prevention.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 107 - Sat, 17 Apr 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed: 2ta notun medium (list-e nai emon, nijer pochondo-e), 25 min each, hint chhara.
- [ ] **Lab/Mock (70 min):** HLD mock: Uber (45 min).
- [ ] Feedback/learning likhechi

#### Day 108 - Sun, 18 Apr 2027 (Sunday: review)
- [ ] **Review (60 min):** Weak pattern list update koro, shob red/yellow problem abar plan-e bosao.
- [ ] **Behavioral (40 min):** Stories abar aloud practice koro (2 min limit).
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 15 complete**

---

### Week 16 (19 Apr - 25 Apr): DSA Second Pass II | HLD V: Metrics, Ad Aggregator, Scheduler, Collaboration, Search

*DSA theme:* Mixed timed practice  |  *Design/CS theme:* HLD V: Metrics, Ad Aggregator, Scheduler, Collaboration, Search

#### Day 109 - Mon, 19 Apr 2027
- [ ] **DSA (70 min):** 70 min: 3 mixed problem: Rotate List (61), Reverse Words in a String (151), Product of Array Except Self (238) redo.
- [ ] **Design (50 min):** Design Metrics/Logging system: ingestion, time-series DB, aggregation, alerting.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 110 - Tue, 20 Apr 2027
- [ ] **DSA (70 min):** Design-style: Design Circular Queue (622), Design Hit Counter (362, P), Logger Rate Limiter (359, P), Time Based Key-Value Store redo, Insert Delete GetRandom O(1) redo.
- [ ] **Design (50 min):** Design Ad Click Aggregator: stream processing, windowing, exactly-once, Kafka + Flink.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 111 - Wed, 21 Apr 2027
- [ ] **DSA (70 min):** Binary search + greedy mix: Find K Closest Elements (658), Heaters (475), Candy (135), Queue Reconstruction by Height (406), Minimum Number of Refueling Stops (871).
- [ ] **Design (50 min):** Distributed lock, leader election (Raft overview), ZooKeeper/etcd. Design Distributed Job Scheduler.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 112 - Thu, 22 Apr 2027
- [ ] **DSA (70 min):** Graph + DP mix: Number of Closed Islands (1254), Minimum Falling Path Sum (931), Maximal Square redo, Longest Increasing Subsequence redo.
- [ ] **Design (50 min):** Design Google Docs (collaborative editing): OT vs CRDT overview, presence, versioning.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 113 - Fri, 23 Apr 2027
- [ ] **DSA (70 min):** DSA mock: 2 medium problem 70 min-e, interviewer-er moto bole bole solve koro, test case nijei likho.
- [ ] **Design (50 min):** Design Search Engine basics: inverted index, ranking, Elasticsearch basics.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 114 - Sat, 24 Apr 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Timed (70 min): 2ta hard, hint chhara. Na parle editorial pore porer din redo.
- [ ] **Lab/Mock (70 min):** HLD mock: Ad Click Aggregator ba Metrics system (45 min).
- [ ] Feedback/learning likhechi

#### Day 115 - Sun, 25 Apr 2027 (Sunday: review)
- [ ] **Review (60 min):** Shob problem log review: kon pattern ekhono slow?
- [ ] **Behavioral (40 min):** Behavioral: ekta full mock behavioral round (6 question), record koro.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 16 complete**

---

### Week 17 (26 Apr - 02 May): Revision by Pattern + Mock I

*DSA theme:* Pattern revision, speed  |  *Design/CS theme:* HLD revision (timed redo)

#### Day 116 - Mon, 26 Apr 2027
- [ ] **DSA (70 min):** Revision: Arrays/Hash/Two pointers/Sliding window. Checklist-er weak 3ta redo + 1ta notun: Longest Turbulent Subarray (978).
- [ ] **Design (50 min):** HLD redo (35 min each, voice-e): URL shortener + Rate limiter.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 117 - Tue, 27 Apr 2027
- [ ] **DSA (70 min):** Revision: Stack/Binary Search/Linked List. Weak 3ta redo + Remove Duplicates from Sorted Array II (80), Asteroid Collision (735), Online Stock Span (901).
- [ ] **Design (50 min):** HLD redo: Notification + News Feed.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 118 - Wed, 28 Apr 2027
- [ ] **DSA (70 min):** Revision: Trees/Heap/Trie. Weak 3ta redo + Binary Tree Zigzag/Right View variants, Kth Largest in BST.
- [ ] **Design (50 min):** HLD redo: Chat + YouTube.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 119 - Thu, 29 Apr 2027
- [ ] **DSA (70 min):** Revision: Graph/Backtracking. Weak 3ta redo + Number of Distinct Islands (694, P) ba Word Search variants.
- [ ] **Design (50 min):** HLD redo: Dropbox + Web Crawler.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 120 - Fri, 30 Apr 2027
- [ ] **DSA (70 min):** Revision: DP/Greedy. Weak 3ta redo + Longest String Chain (1048), Maximum Length of Repeated Subarray (718).
- [ ] **Design (50 min):** HLD redo: Uber + Payment system.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 121 - Sat, 01 May 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Full mock interview: 1 DSA (45 min) + 1 HLD (45 min) + 30 min self-feedback. Friend/Pramp/interviewing.io.
- [ ] **Lab/Mock (70 min):** Mock-er feedback likho: ki bhalo, ki kharap, kothay time gelo.
- [ ] Feedback/learning likhechi

#### Day 122 - Sun, 02 May 2027 (Sunday: review)
- [ ] **Review (60 min):** Mock-er weak point-gulo-er upor 2 hour-er plan baniye next week-e bosao.
- [ ] **Behavioral (40 min):** Amazon Leadership Principles list pore dekho ar nijer story-r sathe map shuru koro.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 17 complete**

---

### Week 18 (03 May - 09 May): Company Focus: Amazon

*DSA theme:* Amazon-style coding (medium) + LLD  |  *Design/CS theme:* Leadership Principles stories + LLD

#### Day 123 - Mon, 03 May 2027
- [ ] **DSA (70 min):** OA simulation (70 min): Top K Frequent Words (692), Rotting Oranges (994).
- [ ] **Design (50 min):** LP stories 1-4: Customer Obsession, Ownership, Invent and Simplify, Are Right A Lot. Protita STAR format-e likho.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 124 - Tue, 04 May 2027
- [ ] **DSA (70 min):** Number of Islands (200), Merge Intervals (56), Group Anagrams (49), K Closest Points (973).
- [ ] **Design (50 min):** LP stories 5-8: Learn and Be Curious, Hire and Develop the Best, Insist on the Highest Standards, Think Big.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 125 - Wed, 05 May 2027
- [ ] **DSA (70 min):** LRU Cache (146), Min Stack (155), Word Break (139), Partition Labels (763), Trapping Rain Water (42).
- [ ] **Design (50 min):** LP stories 9-12: Bias for Action, Frugality, Earn Trust, Dive Deep.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 126 - Thu, 06 May 2027
- [ ] **DSA (70 min):** Search Suggestions System (1268), Task Scheduler (621), Course Schedule (207), Subarray Sum Equals K (560).
- [ ] **Design (50 min):** Baki LP (Have Backbone, Deliver Results, ar notun jora principle) - official Amazon LP page check kore update koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 127 - Fri, 07 May 2027
- [ ] **DSA (70 min):** Amazon-style LLD (timed 40 min): Parking Lot ba Amazon Locker. Sathe 1ta easy coding.
- [ ] **Design (50 min):** Bar Raiser mock: 6ta LP question random, 2 min-e answer, record koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 128 - Sat, 08 May 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Full Amazon loop simulation (2 ghonta): 1 coding (40 min) + 1 LLD (40 min) + 3 LP question (30 min) + 10 min review.
- [ ] **Lab/Mock (70 min):** Feedback note: LP answer-e metrics ache ki? 'I' use korechho ki 'we'?
- [ ] Feedback/learning likhechi

#### Day 129 - Sun, 09 May 2027 (Sunday: review)
- [ ] **Review (60 min):** Weak LP story fix koro.
- [ ] **Behavioral (40 min):** Amazon-er jonno final story bank (8-10ta story x multiple LP) verify koro.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 18 complete**

---

### Week 19 (10 May - 16 May): Company Focus: Google

*DSA theme:* Hard graph/DP, follow-ups, optimal solution  |  *Design/CS theme:* Googleyness + large-scale design

#### Day 130 - Mon, 10 May 2027
- [ ] **DSA (70 min):** Shortest Path Visiting All Nodes (847), Minimum Knight Moves (1197, P), Making A Large Island (827).
- [ ] **Design (50 min):** Design Google Docs collaboration deep dive (OT vs CRDT) - abar explain koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 131 - Tue, 11 May 2027
- [ ] **DSA (70 min):** Russian Doll Envelopes (354), Palindrome Partitioning II (132), Burst Balloons redo.
- [ ] **Design (50 min):** Search/typeahead redo with scale number (QPS, storage, latency).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 132 - Wed, 12 May 2027
- [ ] **DSA (70 min):** Serialize and Deserialize N-ary Tree (428), Word Search II redo, Design In-Memory File System (588), Maximum Frequency Stack (895).
- [ ] **Design (50 min):** Design distributed message queue (Kafka internals: log segment, replication, ISR).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 133 - Thu, 13 May 2027
- [ ] **DSA (70 min):** Median of Two Sorted Arrays redo, Minimum Number of Days to Make m Bouquets (1482), Maximum Profit in Job Scheduling (1235).
- [ ] **Design (50 min):** Design Google Calendar/scheduler.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 134 - Fri, 14 May 2027
- [ ] **DSA (70 min):** 2ta problem solve koro, tarpor protitar 3ta follow-up answer koro: scale barle ki hobe, memory kom hole ki hobe, streaming input hole ki hobe.
- [ ] **Design (50 min):** Googleyness: collaboration, ambiguity, humility, challenging situation-er story prepare koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 135 - Sat, 15 May 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Google mock: 2 coding (45 min each) + 30 min Googleyness/behavioral.
- [ ] **Lab/Mock (70 min):** Feedback: communicate korte korte solve korechho ki? Test case nijei likhechho ki?
- [ ] Feedback/learning likhechi

#### Day 136 - Sun, 16 May 2027 (Sunday: review)
- [ ] **Review (60 min):** Google-er jonno weak topic list update koro.
- [ ] **Behavioral (40 min):** Googleyness story review.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 19 complete**

---

### Week 20 (17 May - 23 May): Company Focus: Meta (+ AI-assisted round)

*DSA theme:* Speed (2 problems per 45 min), Meta-tagged  |  *Design/CS theme:* Product design + AI-assisted coding practice

#### Day 137 - Mon, 17 May 2027
- [ ] **DSA (70 min):** Valid Palindrome II (680), Minimum Remove to Make Valid Parentheses (1249), Binary Tree Vertical Order Traversal (314, P), Dot Product of Two Sparse Vectors (1570, P), Next Permutation (31).
- [ ] **Design (50 min):** Product design: Instagram feed/stories - API, schema, components.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 138 - Tue, 18 May 2027
- [ ] **DSA (70 min):** Subarray Sum Equals K (560), Random Pick with Weight (528), LCA of a Binary Tree III (1650, P), Simplify Path (71), Buildings With an Ocean View (1730, P).
- [ ] **Design (50 min):** Design Facebook Messenger / live comments.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 139 - Wed, 19 May 2027
- [ ] **DSA (70 min):** Speed drill: 2 medium problem 35 min-e: Add Strings (415) + Merge Sorted Array (88); Kth Largest Element (215) + Clone Graph (133).
- [ ] **Design (50 min):** Design Friend suggestion / news feed ranking overview.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 140 - Thu, 20 May 2027
- [ ] **DSA (70 min):** AI-assisted coding practice: koyek-stage-er ekta chhoto project (jemon in-memory database/rate limiter) AI assistant soho koro. AI diye scaffold + test likhao, tarpor AI-r code nijer review koro, bug khujo, trade-off explain koro.
- [ ] **Design (50 min):** AI round-e ki dekhe: problem-solving, code review judgement, AI-ke direction deya, nijer control rakha. Notes likho.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 141 - Fri, 21 May 2027
- [ ] **DSA (70 min):** AI-assisted practice #2: existing codebase-e failing test fix + notun feature add. Sob kichu bole bole koro.
- [ ] **Design (50 min):** Meta values (move fast, focus on impact, be bold) onujayi 4ta story ready koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 142 - Sat, 22 May 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Meta mock: 2 coding (35 min each) + 20 min behavioral + 30 min HLD outline.
- [ ] **Lab/Mock (70 min):** Recruiter-ke jiggesh korar list: AI round ache ki, koyta coding round, design round type.
- [ ] Feedback/learning likhechi

#### Day 143 - Sun, 23 May 2027 (Sunday: review)
- [ ] **Review (60 min):** Speed drill-er jei problem 20 min-er beshi legechhe segulo redo.
- [ ] **Behavioral (40 min):** Meta behavioral final review.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 20 complete**

---

### Week 21 (24 May - 30 May): Company Focus: Apple, Netflix + Weak Areas

*DSA theme:* Weak-area deep dive  |  *Design/CS theme:* Language depth, resilience, culture

#### Day 144 - Mon, 24 May 2027
- [ ] **DSA (70 min):** Weak area #1 (checklist-er shobcheye beshi red topic): 4ta problem, easy theke hard.
- [ ] **Design (50 min):** Weak HLD design #1 abar full redo + feedback.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 145 - Tue, 25 May 2027
- [ ] **DSA (70 min):** Weak area #2: 4ta problem.
- [ ] **Design (50 min):** Weak HLD design #2 redo.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 146 - Wed, 26 May 2027
- [ ] **DSA (70 min):** Weak area #3: 4ta problem.
- [ ] **Design (50 min):** Weak LLD design redo (random).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 147 - Thu, 27 May 2027
- [ ] **DSA (70 min):** Apple-style: language depth. Nijer language-er internals (memory, concurrency, async, GC), 2ta medium problem Python/TS-e clean code-e.
- [ ] **Design (50 min):** Apple: team-specific hoy tai job description porho, API design ar quality/testing niye alochona prepare koro.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 148 - Fri, 28 May 2027
- [ ] **DSA (70 min):** Netflix-style: 2ta medium + code review mindset.
- [ ] **Design (50 min):** Netflix: culture memo (Freedom & Responsibility) pora, candid feedback-er 3ta story. Resilience: circuit breaker, chaos engineering, A/B testing platform, recommendation pipeline overview.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 149 - Sat, 29 May 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Mixed mock: 2 coding + 1 HLD, notun problem (age dekho nai emon).
- [ ] **Lab/Mock (70 min):** Feedback + final weak list.
- [ ] Feedback/learning likhechi

#### Day 150 - Sun, 30 May 2027 (Sunday: review)
- [ ] **Review (60 min):** Shob problem log review: ekhono kon pattern-e bhoy lage?
- [ ] **Behavioral (40 min):** Resume final: impact-metrics soho, 1 page. LinkedIn update.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 21 complete**

---

### Week 22 (31 May - 06 Jun): Final Mocks & Taper

*DSA theme:* Full mock loops, light revision  |  *Design/CS theme:* Cheat-sheet revision

#### Day 151 - Mon, 31 May 2027
- [ ] **DSA (70 min):** Full mock #1 (DSA 45 + HLD 45 + 30 review). Notun problem.
- [ ] **Design (50 min):** Mock-er review: shobcheye kharap 3ta mistake likho.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 152 - Tue, 01 Jun 2027
- [ ] **DSA (70 min):** Light: cheat sheet porho (DSA templates), 2ta easy-medium revise.
- [ ] **Design (50 min):** HLD cheat sheet porho (building blocks, numbers, trade-offs).
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 153 - Wed, 02 Jun 2027
- [ ] **DSA (70 min):** Full mock #2 (DSA 45 + LLD 45 + 30 review).
- [ ] **Design (50 min):** Fix koro: mock #1/#2-er common mistake.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 154 - Thu, 03 Jun 2027
- [ ] **DSA (70 min):** Behavioral run-through: shob story bole bole 2 min-e bolo, record koro.
- [ ] **Design (50 min):** 'Tell me about yourself', 'Why us', questions-to-ask abar practice.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 155 - Fri, 04 Jun 2027
- [ ] **DSA (70 min):** Full mock #3 ba rest (jodi klanto).
- [ ] **Design (50 min):** Light revision, valo ghum.
- [ ] 5-line note + 3 interview question voice-e answer korechi
- [ ] Problem log update korechi

#### Day 156 - Sat, 05 Jun 2027 (Saturday: timed + lab/mock)
- [ ] **Timed DSA (50 min):** Final mock: real interview-er moto time, camera on, notun problem.
- [ ] **Lab/Mock (70 min):** Final feedback + checklist complete.
- [ ] Feedback/learning likhechi

#### Day 157 - Sun, 06 Jun 2027 (Sunday: review)
- [ ] **Review (60 min):** Taper: notun kichu shikhbe na. Plan: application, referral, recruiter-er sathe schedule.
- [ ] **Behavioral (40 min):** Plan complete! Ekhon apply koro, mock continue rakho (weekly 2 mock), ar LeetCode 3-4 din/week maintain koro.
- [ ] **Next week plan (20 min):** weak topic + schedule dekhe nilam
- [ ] **Week 22 complete**

---

## 5. Master checklists

### 5.1 DSA pattern checklist (nijer hate scratch theke likhte parle tick)
- [ ] Hash map frequency/lookup
- [ ] Prefix sum + hashmap
- [ ] Two pointers
- [ ] Sliding window (fixed + variable)
- [ ] Monotonic stack
- [ ] Fast-slow pointer (linked list)
- [ ] Binary search (3 types)
- [ ] Sort + intervals/sweep line
- [ ] Tree DFS (return value + global)
- [ ] Tree BFS (level order)
- [ ] BST operations
- [ ] Trie
- [ ] Heap / top-K / two heaps
- [ ] Graph BFS/DFS + grid
- [ ] Topological sort
- [ ] Union-Find
- [ ] Dijkstra
- [ ] MST (Kruskal/Prim)
- [ ] Backtracking
- [ ] 1D DP
- [ ] 2D DP / LCS / Edit distance
- [ ] Knapsack variants
- [ ] Greedy
- [ ] Bit manipulation
- [ ] Design data structure (LRU/LFU etc.)

### 5.2 SQL & Database checklist
- [ ] SQL joins (all types) bolte ar likhte pari
- [ ] Subquery, correlated subquery
- [ ] Window functions (RANK, LAG, running total)
- [ ] CTE + recursive CTE
- [ ] LeetCode SQL 30+ problem solved
- [ ] ER modeling + normalization (1NF-BCNF)
- [ ] Multi-tenant schema strategies
- [ ] B-tree index + composite index rule
- [ ] EXPLAIN ANALYZE porte pari
- [ ] N+1, keyset pagination, partitioning
- [ ] WAL, B-tree vs LSM
- [ ] ACID + isolation level + anomaly
- [ ] MVCC + locking (FOR UPDATE, deadlock)
- [ ] 1M row index lab complete

### 5.3 Networking checklist
- [ ] OSI/TCP-IP layer
- [ ] IP, subnet/CIDR, NAT
- [ ] TCP handshake, flow/congestion control
- [ ] UDP + QUIC
- [ ] DNS resolution + record type
- [ ] HTTP/1.1 vs 2 vs 3
- [ ] Caching headers + CORS
- [ ] TLS handshake + certificate
- [ ] OWASP top vulnerability (XSS, CSRF, SQLi, SSRF)
- [ ] WebSocket vs SSE vs long polling
- [ ] L4 vs L7 load balancer
- [ ] 'google.com type korle ki hoy' 10 min-e bolte pari
- [ ] TCP echo server lab complete

### 5.4 OS & Computer Architecture checklist
- [ ] Process vs thread, context switch
- [ ] IPC methods
- [ ] CPU scheduling algorithms (calculate korte pari)
- [ ] Mutex/semaphore/monitor
- [ ] Deadlock (4 condition, Banker's)
- [ ] Producer-consumer code
- [ ] Virtual memory, paging, TLB, page fault
- [ ] Page replacement (LRU, Clock)
- [ ] Blocking vs non-blocking vs async I/O, epoll
- [ ] Node event loop / GIL / threads vs async
- [ ] CPU pipeline, branch prediction
- [ ] Cache hierarchy, locality, MESI, false sharing
- [ ] Latency numbers mukhosto

### 5.5 OOP & language checklist
- [ ] 4 pillars + real example
- [ ] Abstract class vs interface
- [ ] Overloading vs overriding
- [ ] Composition vs inheritance
- [ ] DI/IoC
- [ ] SOLID (code example soho)
- [ ] Closure, prototype, event loop, async
- [ ] Clean/hexagonal architecture + DDD
- [ ] Testing (unit/integration, mock vs stub)
- [ ] Creational/Structural/Behavioral patterns

### 5.6 Distributed systems checklist
- [ ] Fallacies of distributed computing, failure models
- [ ] Lamport + vector clock
- [ ] Replication (single/multi/leaderless)
- [ ] Consistency models + CAP/PACELC
- [ ] Partitioning + consistent hashing
- [ ] Raft (leader election + log replication)
- [ ] 2PC, saga, outbox, idempotency
- [ ] Gossip, failure detector, distributed lock + fencing
- [ ] Kafka internals
- [ ] Retry/circuit breaker/backpressure/load shedding
- [ ] Distributed KV store capstone complete

### 5.7 System design (HLD) checklist (35-40 min-e voice-e design korte parle tick)
- [ ] URL Shortener
- [ ] Rate Limiter
- [ ] Key-Value Store
- [ ] Unique ID Generator
- [ ] Notification System
- [ ] News Feed
- [ ] Chat System
- [ ] YouTube/Netflix
- [ ] Dropbox/Drive
- [ ] Web Crawler
- [ ] Autocomplete
- [ ] Uber/Nearby
- [ ] Payment System
- [ ] Flash Sale / E-commerce
- [ ] Ticket Booking
- [ ] Metrics/Logging
- [ ] Ad Click Aggregator
- [ ] Distributed Scheduler/Lock
- [ ] Google Docs (collab)
- [ ] Search Engine

### 5.8 LLD checklist
- [ ] Logger
- [ ] Parking Lot
- [ ] LRU/LFU Cache
- [ ] Elevator
- [ ] Vending Machine / Tic-Tac-Toe / Chess
- [ ] Library Management
- [ ] Splitwise
- [ ] BookMyShow
- [ ] Rate Limiter (LLD)
- [ ] ATM
- [ ] Pub/Sub Notification
- [ ] Concurrency basics in LLD

### 5.9 Behavioral story bank (STAR, metrics soho)
- [ ] Proud achievement
- [ ] Failure/mistake + learning
- [ ] Ownership beyond role
- [ ] Tight deadline/pressure
- [ ] Mentoring/leading
- [ ] Disagreement with manager/senior
- [ ] Measurable impact (number soho)
- [ ] Ambiguity
- [ ] Conflict with teammate
- [ ] Customer/user-focused decision
- [ ] 'Tell me about yourself' (2 min)
- [ ] 'Why this company?' (Amazon / Google / Meta)
- [ ] Questions to ask the interviewer
- [ ] Amazon LP mapping complete

### 5.10 Final readiness checklist
- [ ] Mock interview 8+ complete
- [ ] Medium problem 25-30 min-e solve korte pari
- [ ] Hard problem-er approach 40 min-e bolte pari
- [ ] 5ta HLD design 40 min-e smoothly korte pari
- [ ] 3ta LLD design 45 min-e code soho korte pari
- [ ] SQL query (window function soho) 10 min-e likhte pari
- [ ] CS fundamentals question (OS/network/DB/distributed) 2 min-e clear answer dite pari
- [ ] Sob story 2 min-e bolte pari
- [ ] Resume 1-page, impact metrics soho
- [ ] Referral/application list ready
- [ ] Recruiter-ke format jiggesh korechi (round, AI round, level)

---

## 6. Problem log (spaced repetition)

| Date | Problem (LC #) | Pattern | Time | Result (OK / Slow / Fail) | Mistake / Learning | Redo +3d | Redo +7d | Redo +30d |
|---|---|---|---|---|---|---|---|---|
| | | | | | | [ ] | [ ] | [ ] |
| | | | | | | [ ] | [ ] | [ ] |
| | | | | | | [ ] | [ ] | [ ] |

## 7. Fundamentals Q&A log

Protidin 3ta question-er answer voice-e dile ekhane likho (question + weak/ok/strong).

| Date | Topic | Question | Self-rating (weak/ok/strong) | Redo date |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

## 8. Weekly self-score (Sunday-te likho)

| Week | Problems solved | Redo done | Fundamentals/Design done | Confidence (1-5) | Biggest weakness |
|---|---|---|---|---|---|
| W1 | | | | | |
| W2 | | | | | |
| W3 | | | | | |
| W4 | | | | | |
| W5 | | | | | |
| W6 | | | | | |
| W7 | | | | | |
| W8 | | | | | |
| W9 | | | | | |
| W10 | | | | | |
| W11 | | | | | |
| W12 | | | | | |
| W13 | | | | | |
| W14 | | | | | |
| W15 | | | | | |
| W16 | | | | | |
| W17 | | | | | |
| W18 | | | | | |
| W19 | | | | | |
| W20 | | | | | |
| W21 | | | | | |
| W22 | | | | | |

## 9. Shesh kotha

- Plan shesh hole roughly 400+ problem, 30+ SQL query, CS fundamentals-er shob core topic, 25+ design ar 8+ mock complete hobe.
- Week 12-14-er por practice hishebe kichu company-te apply kora jete pare, target company-te final-e Week 20-22-er por.
- Fundamentals weeks (1-8) e DSA slot jeno miss na hoy: DSA-er consistency shobcheye boro risk.
- Plan beshi fast/slow mone hole week-er shonkha adjust koro. 2 ghonta/din consistency-i main jinish.
