# Background
## Computer Architecture
1 Byte = 8 bits (0 or 1)

<img width="400" alt="Screenshot 2024-12-19 at 12 06 05" src="https://github.com/user-attachments/assets/fab02f6b-0129-4c14-8877-dbca9b45c755" />

### Disk
- Persistent: data is persisted regardless of the state of the machine (turned on/off).
- Memory: TBs, Speed: $\frac{1}{10^3}$ seconds.
- Types: HDD vs SSD

  |    HDD     |     SSD      |
  | ---------- | ------------ |
  | Mechanical | Electronical |
  |   Slower   |    Faster    |
  | Read/write |   Read/write |

### RAM
- Not persistent (volatile), a lot smaller size than disk.
- Memory: GBs/MBs, Speed: 10-100 times faster than disk.
- RAM and disk don't directly communicate with each other, but reply on CPU to facilitate data transfer between them.

### CPU
- All computations are done.
- Read/write from the RAM/disk: <br/>
  i. We write a code and run. <br/>
  ii. CPU translates the code into binary instructions (bytes) in RAM. <br/>
  iii. CPU executes these instructions and manipulates any data stored in either RAM or disk as instructed. <br/>

### Caches
- Whenever the read operation is requested, the cache is checked before RAM/disk.
  - If data requested is in the cache and is unchanged: data fetched from the cache (FASTER).
  - If not in cache, data fetched from RAM/disk.
- Memory: KBs, Speed: nanoseconds.

### Moore's Law
While the number of transistors doubles, the cost of computers tends to cut in half. But recently, the transistors number and computer speed are plateau.

$\rightarrow$ Quantum computing, qubit, ...

## Application Architecture
<img width="563" alt="Screenshot 2024-12-18 at 21 03 24" src="https://github.com/user-attachments/assets/6ea6187a-aa84-4c10-a145-34d979844911" />

- Build & deploy code in CI/CD.
- Server and a storage (database, cloud etc) are connected through a network.
- Scaling
  - Vertical scaling: Upgrading components within the same computer, easier solution for simple applications.
  - Horizontal scaling: Having multiple servers, more preferred but require more engineering effort.
- Servers interact with external servers through APIs.
- Logging and Metrics
  - Logging service: Give developer a log of all the activity that happened. For better reliability, commonly written to another external server.
  - Metrics service: Collect data from different resources, CPU, network traffic, etc, and give insight for server's behaviour and identify potential bottlenecks.
- Alerts: Whenever a certain metric fails to meet the target, the developers receive a push notification.

**To-Do: Add my other summary note saved in the iPad to here for a more detailed overview.**

## Design Requirements
Three points to consider: Moving data, Storing data, Transforming data
- Moving data: local data movement < data movement between clients/servers that are geographically dispersed.
- Storing data: we choose how we store data (databases, blob stores, file systems, distributed file systems, ...) and which way will be the most efficient (array, BST, ...).
- Transforming data: ex, we are given some medical records, and we want to filter the patients by age.

Good design consider: Availability, Reliability, Fault Tolerance, Redundancy, Throughput, and Latency.

### Availability
$$Availability=\frac{uptime}{uptime + downtime}$$
- Downtime: planned vs unplanned
  - Planned downtime: software update, verification, or back-up
  - Unplanned downtime: software failure, natural disaster
- A good target availability: 99.999% (five 9s)
- Availability measure can be used to define SLOs (objective), SLAs (agreement)

### Reliability
System's ability to perform its intended functions without failure or errors over a specified period of time.

### Fault Tolerance
How well the system can detect and heal itself from a problem.

### Redundancy
To have fault tolerance, we can have a redundant server.

### Throughput
The amount of data or operations we can handle over some period of time.
- Can be improved by horizontal scaling.
- Different throughput measure:
  - \# of requests/second: Measures how often the server is contacted.
  - queries/second: Measures how often the data is accessed or manipulated.
  - bytes/second: Measures how much data is moved or processed.

### Latency
The amount of time it takes for each individual request to be completed (round trip). Reason varies from networks to RAM, cache, etc.

# Networking
## Basics
IP Address: Distinct numeric identifier for every device connected to a computer network.
- Main types: IPv4, IPv6
  - IPv4: 32-bit, consisting of four octets (0.0.0.0 - 255.255.255.255)
  - IPv6: 128-bit, consisting of eight octets (`xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx`)

<div style="display: flex; justify-content: space-around;">
  <img src="https://github.com/user-attachments/assets/5d579175-6a04-464f-86c6-09c5d22be513" alt="IMG_BEC1EDC1A0AF-1" width="300">
  <img src="https://github.com/user-attachments/assets/8a0f5c81-6d7a-4386-9f05-8803fe5482a4" alt="IMG_1D92D2C021F7-1" width="300">
</div>

- Data packet: header, data, trailer
  - IP Header: Source & destination IP addresses.
  - TCP: Ensure data packets arrive in the right sequence, TCP packet's payload (data) contains both HTTP header, HTTP payload.

Public vs Private network
- Public IP address: Supplied by ISP, reachable from any device on the internet $\rightarrow$ utilised to communicate between separate networks.
- Private IP address: Only reachable within a LAN.

Static vs Dynamic IP addresses
- Dynamic IP: Temporary IP addresses, reducing the need for manual configuration. Commonly used for ***clients*** due to its better adaptability in managing the restricted pool of available IP.
- Static IP: Require manual configuration, commonly used for servers.

Ports: numeric identifier that distinguishes between multiple applications/services running on a single device.
|   #  | Protocol | Transport protocol |  Role  |
| ---- | -------- | ------------------ | ------ |
|  80  |   HTTP   |        TCP         | Web       |
|  443 |   HTTPS  |        TCP         | Secured web (SSL)       |
|  110 |   POP3   |        TCP         | Post office       |
|  25  |   SMTP   |        TCP         | Simple mail transfer   |
|  22  |   SSH    |        TCP         | Secure shell for secure login  |
|  53  |   DNS    |        UDP         | Domain name server       |
|  20  |   FTP    |        TCP         | File transfer - data   |

## TCP vs UDP
### TCP
Ensures that any lost packets are reliably delivered by `3-way handshake`:
- Step 1 (SYN): Client sends a segment with SYN to the server to establish a connection.
- Step 2 (SYN + ACK): Server responds to the client request with SYN-ACK signal bits set.
- Step 3 (ACK): Client acknowledges the response and start the actual data transfer.

It guarantees reliability, but slower.

### UDP
UDP doesn't attempt to resend lost packets or reorder them
- Fast
- Commonly used in video streaming or gaming

## DNS: Domain name system
<img src="https://github.com/user-attachments/assets/abe84224-cbaa-4f03-85c9-1d89684ff80e" alt="IMG_B95DCD61F498-1" width="400">

- DNS is managed by ICANN: ICANN resell the domain names to domain registrars like GoDaddy, Google Domains, etc.
- DNS records: Store information about domain/subdomain.
- If a server has a static IP address, local computer store that IP in cache/memory: speed $\uparrow$

### Anatomy of a URL
<div style="display: flex; justify-content: space-around;">
  <img src="https://github.com/user-attachments/assets/9ba8df71-22bb-4cfa-aed4-18b1b73d1dca" alt="https" width="400">
  <img src="https://github.com/user-attachments/assets/b3a43860-3210-4f05-a5ef-3cc75b13503c" alt="ftp" width="400">
  <img src="https://github.com/user-attachments/assets/8439d7d1-00af-4746-8ef4-6a7dff34a977" alt="ssh" width="400">
</div>

- `ftp://`: To access files & directories on remote servers.
- `ssh://`: For secure remote connections to servers/computers.

### Top level domain (TLD)
Categorize and classify websites based on their intended purpose or industry.
- `.com` for commercial websites, `.io` for tech companies.

### Ports
HTTP and HTTPS default to certain port numbers, 80 and 443 respectively, so port # is not specified in a URL.

However, for non-standard port like 8080, it must be specified in the URL like `localhost:8080`.

# APIs
## HTTP
### Client-Server Model
- Client (caller): App/system that accesses a service made available by a server.
- Server (callee): Computer/device/software that provides resources, data, services, or functionality to the client.

Client and server are interchangeable: P2P, Google, etc.

### RPCs: Remote Procedure Call
It provides the ability for a program to perform "functions" on a separate machine (without executing codes).

### HTTP
Built on top of IP, TCP -- request/response protocol.
- It tells how data should be formatted/transmitted over the web and how servers/browsers should respond to different commands.
- Once a browser receives the HSTS policy through an HTTPS response header, it'll automatically upgrade all subsequent HTTP requests to HTTPS for added security.

<img src="https://github.com/user-attachments/assets/43fead4b-7c77-4f85-bd60-a409c4bc069d" alt="http-request" width="500">

- Request Method: Indicate the desired action to be performed on the provided resource.
  - PUT method is idempotent: When the same PUT request is repeated, the outcome remains consistent.
  - DELETE method is idempotent: First call return a status code 200 (ok) and any additional delete calls will return 404 (not found).

  |   Method  |  Action  |  Idempotent?  |
  | --------- | -------- | ------------- |
  |    GET    |  Retrieve resource  |  O  |
  |    POST   |  Send data to create a new resource  |  X  |
  |    PUT    |  Update  |  O  |
  |   DELETE  |  Delete  |  O  |

- Request URL/URI: Specify where the request should be made. It can contain the path `/result` and parameter `?search_query=neetcode`.
- Headers: Provide additional information about the request.
  - HTTP Request Headers: Type of data the client can accept.
  - HTTP Response Headers: Set cookies (Set-Cookies), specify caching behaviour (Cache-control), Content-Type (i.e., `text/html`)
- Body: Only POST or PUT contains the body(=data).

**HTTP Status Codes** inform the state of client's requests.
- **Information responses (100-199)**: Client's request is received and being processed.
   - `100 Continue`: "Everything is in order so far"
   - `101 Switching Protocols`: "Server is switching to a different protocol"
- **Successful responses (200-299)**
   - `200 OK`
   - `201 Created`: Request has succeeded, resulting in the creation of a new resource.
- **Redirection messages (300-399)**: Requested resource has been assigned a new permanent URL.
   - `300 Multiple Choices`: Request has more than one possible response.
   - `301 Moved Permanently`: Requested resource has been permanently moved to a new location.
- **Client error responses (400-499)**
   - `400 Bad Request`: Request is invalid or cannot be understood.
   - `401 Unauthorized`: Client attempts to access a protected resource without proper authentication or authorization.
- **Server error responses (500-599)**: Error has occurred on the server side.

### SSL/TLS
We need SSL/TLS because HTTP is vulnerable to man-in-the-middle (MITM) attacks. Web data is accessible and alterable by anyone.

With SSL/TLS, web data remains inaccessible and unalterable by unauthorized parties.
- HTTPS = HTTP + TLS

## WebSockets
WebSocket is a protocol that facilitates two-way communication between a client and a server $\rightarrow$ back-and-forth data transmission & real-time updates.
- Commonly used in chat/live streaming/real-time gaming apps.
- Establishing a WebSocket connection: <br/>
  1. Client sends a **WebSocket Handshake request** (=HTTP upgrade request with some special headers). <br/>
  2. Server response (Handshake Response): If server supports WebSocket protocol and is willing to accept the connection, return status code 101. <br/>
  3. Data transfer: The client and server send data between each other in real time. <br/>

- WebSocket connections use port 80 (=HTTP), WebSocket Secure connections use port 443 (=HTTPS).
- Only only devices/browsers, but also the network should support WebSocket connections.

## API Paradigms
API is a set of definitions and protocols for building and integrating application software.

### REST APIs
REST APIs are the type of API architecture that communicates through HTTP requests to perform standard database functions like CRUD within a resource.
- REST APIs require a client-server architecture
  - It enables independent development and updates for both the client and server.
- REST APIs are Stateless
  - Each client request must have all necessary information to understand/process the request.
  - Server shouldn't retain any previous client requests.
  - Works well with horizontal scaling: No need to manage/update servers.
- Pagination: `https://youtube.com/videos?offset=10&limit=10`

JSON
- Widely used data format in web operation.
- key-value pairs in double quotes (string)
```json
{
  "firstName": "John",
  "lastName": "Smith",
  "isAlive": true,
  "age": 27,
  "address": {
    "streetAddress": "21 2nd Street",
    "city": "New York",
    "state": "NY",
    "postalCode": "10021-3100"
  },
  "phoneNumbers": [
    {
      "type": "home",
      "number": "212 555-1234"
    },
    {
      "type": "office",
      "number": "646 555-4567"
    }
  ],
  "children": ["Catherine", "Thomas", "Trevor"],
  "spouse": null
}
```
- Common challenges: Over-fetching, Under-fetching

### GraphQL APIs
This architecture deals with over/under fetching issues of REST APIs. Clients can precisely specify the required data within a single request, regardless of how the data is structured on the server.
- Operations: Queries & Mutations
  - Queries: Retrieve data.
  - Mutations: Modify data on the server.
- Operation through a single endpoint, typically HTTP POST endpoint.
- Particularly advantageous in mobile applications or under slower network conditions.

<div style="display: flex; justify-content: space-around;">
  <img src="https://github.com/user-attachments/assets/9f5c85cc-1953-4514-ae77-9011089ecc71" alt="graphql-api" width="400">
  <img src="https://github.com/user-attachments/assets/c46de9a8-03b0-4fba-a0f0-f13af343bb57" alt="rest-api" width="400">
</div>

### gRPC APIs
gRPC Remote Procedure Call provides bi-directional communication.
- Built on top of HTTP/2.
- Commonly used for server-server communication: Faster than REST APIs since gPRC uses protocol buffers, not JSON.
- Provide streaming (! But not compatible with WebSockets !).

Actual gRPC API
```protobuf
// The greeter service definition.
service Greeter {
  // Sends a greeting
  rpc SayHello (HelloRequest) returns (HelloReply) {}
  rpc SayHelloAgain (HelloRequest) returns (HelloReply) {}
}

// The request message containing the user's name.
message HelloRequest {
  string name = 1;
}

// The response message containing the greetings
message HelloReply {
  string message = 1;
}
```

## API Design
- Don't have conflicting end-points, be backwards compatible, and provide pagination.
- API providers can release new versions: Deprecate old API keys and issue and generate new ones for the client.

Good APIs to look over
- Twitter's REST API
- [Reddit](https://www.reddit.com/dev/api/)
- [Instagram](https://developers.facebook.com/docs/)
- [Stripe](https://docs.stripe.com/api)

# Caching
Caching: Process of making copies of data from RAM/disk into CPU's cache memory.
- Advantage: FAST
- Cache capacity is restricted: OS makes thoughtful decisions what data to store in cache.

Steps that client follows to load a resource
1. Check the memory cache
2. Check the disk cache
3. Network request (to server): if resource not in memory/disk

- Cache hit: Cached file found
- Cache miss: Cached file not found

$$\text{cache hit ratio} = \frac{\text{no. of cache hits}}{\text{no. of cache hits} + \text{no. of cache misses}}$$

- Higher ratio is preferable.

### Different caching modes (in server perspective)
- Write-around cache
  - We skip the cache (memory) and write the data to primary storage (disk) $\rightarrow$ Create tweet.
  - When we receive get request to read some tweets, we expect cache miss, copy the tweet from the disk to cache (memory), and return to users.
- Write-through cache
  - We immediately write the data to cache (memory) and then write to the storage.
- Write-back cache
  - Must faster, less reliable.
  - We write the data to the cache and respond to users, and periodically copy the data from cache to storage.

### Eviction Policies
Is a system that determines which items to remove from the cache when the cache is full and new items are being added.
- FIFO (First In First Out)
- LRU (Least Recently Used)
  - Use hashmap, doubly linked list
  - Practice problem [leetcode #146 LRU Cache](https://leetcode.com/problems/lru-cache/description/)
- LFU (Least Frequently Used) <br/>
  i. Implemented using `key-value` pairs: key = item, value = frequency of its usage. <br/>
  ii. Remove the item with the smallest frequency. <br/>
  - Practice problem [leetcode #460 LFU Cache](https://leetcode.com/problems/lfu-cache/description/)

## CDN (Content Delivery Network)
CDN is a group of cache servers that are located around the world.
- Data can be accessed faster from CDN than origin server.
- It speeds up content delivery and reduces load on original server, hence saves bandwidth.
- Content stored in CDN should be static: HTML, CSS, static JS (`main`), images, videos.
  - But modern edge servers can store dynamic content.

### Push CDN
Once new data is added to origin server, it's immediately pushed to all cache servers.
- Only efficient when the added content is efficient, so many users request it.

### Pull CDN
If the data is requested by a client, cache server is checked first, and if the data is not found, cache server retrieve it from the origin server and cache it for future requests.
- Efficient in a scenario that tons of data is generated every second.
- Different CDNs located in different regions will have different content.

In HTTP Headers,
- If cache-control (response) attribute is set to "public", it means the content can be cached by CDN. If it's set to "private", it means CDN is not allowed to cache the content.
- If request URL is set to `~~cdn~~`, it means the content is loaded from CDN, not origin server.

# Proxies
Proxy is an intermediary in network communication.
- Provide privacy
- Increase efficiency through caching
- Allow control over network traffic

### Forward vs Reverse Proxy
<img src="https://github.com/user-attachments/assets/dff2ae79-3ab3-4485-99dc-b17f99ad1396" alt="proxy-types" width="400">

Forward proxy hides the client information (IP) from server.
- ex. When using VPN to watch youtube in some blocked countries.

Reverse proxy hides the destination server from clients.
- Protect servers from attacks like DDoS.
- ex. CDN

### Load Balancers
It distributes the traffic across multiple servers that are horizontally scaled.
- Round Robin
  - Distribute the traffic in a sequential manner.
  - Traffic is equally distributed $\rightarrow$ prevent overloading.
- Weighted Round Robin
  - Network traffic gets distributed based on the computational power of each server: server A with 50% weight, B and C with 25% weight each.
- Least number of connections
  - Useful when requests processed by server take very different amount of time or characteristics.
  - It assigns new requests to the server with the fewest active connections.
- User location
  - Load balancer routes the user's request to the corresponding server that is geographically closest to them.
  - Reduce latency

Layer 4 vs Layer 7 Load Balancing
- Layer 4: Route traffic based on layer 4 data, i.e., IP, TCP port
- Layer 7: Route traffic based on the contents of the requests.
  - Analyse HTTP headers, methods, or body content.
  - More flexible, slower

Additional resources for load balancers: [Maglev](https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/), [Nginx](https://www.f5.com/go/product/welcome-to-nginx), Cloud load balancers provided by AWS/GCP.

### Consistent Hashing
Regular Hashing: Assign the request of clients with the same IP to the same server each time.
- Issue $^{*}$ arises if one of servers goes down: All clients can be redirected to the different server so that future requests lead to cache misses.

Consistent Hashing: Solution of the issue $^{*}$.
- Use a ring-based structure & hash function to map requests to servers.
- If one server goes down, the requests it handled are reassigned to the next available server in a clockwise direction on the ring.
- Advantage is, unchanged servers keep handling their requests as before even after the elimination/addition of one of them.
- Caution: Prevent overflow

# Storage
## SQL
SQL, aka relational database management systems (RDBMS), store persistent data using tables.

### B+ Tree
<img width="400" alt="Screenshot 2024-12-20 at 01 09 24" src="https://github.com/user-attachments/assets/9a352c26-a615-4563-a1fe-1df914794ad5" />

- Multi-way trees that can have more than two children per node.
- All data is stored in the leaf nodes in a sorted order.
- Provide indexing: improve data retrieval speed
  - But it costs additional writes and storage space for index data structure.
  - ex. Phonebook: Pick name field as the index.

### How data is stored
SQL: data stored inside tables.
- Primary key: Uniquely identifies each record (=row).

ex. phonebook
```sql
CREATE TABLE People (
    PhoneNumber int PRIMARY KEY,
    Name varchar(100)
)

CREATE TABLE Homes (
    PhoneNumber int,
    Address varchar(255),
    FOREIGN KEY (PhoneNumber) REFERENCES People(PhoneNumber)
)
```

<img width="400" alt="Screenshot 2024-12-20 at 01 19 50" src="https://github.com/user-attachments/assets/865a78f0-03a4-4fb7-a0d9-9b4002d6ca1b" />

- Foreign keys link data in one table to the data in another table.
- In this example, each row in `Homes` table is associated with a row in the `People` table via foreign key `PhoneNumber`.

### JOINS
Joins: Way to combine records from 2+ tables based on a related column between them.
- `PhoneNumber` in phonebook example:
```sql
SELECT People.name, Homes.address
FROM People
JOIN Homes ON People.PhoneNumber = Homes.PhoneNumber;
```
- It matches the `PhoneNumber` column in both `People` and `Homes` tables.
- It returns the name (from `People`) and address (from `Homes`) for each match.

### Trade-offs of RDMS (SQL)
RDMS databases follow ACID: Atomicity, Consistency, Isolation, Durability.
- Atomicity: All the changes within a single transaction are performed, or none of them are. `Begin` -(operations)- `Commit`
- Consistency: Predefined rules/constraints that maintain the validity of the data throughout the execution of multiple transactions.
- Isolation: Concurrent transactions do not interfere with each other and the effects of one transaction are isolated from other transactions until it is committed.
  - If violate, `dirty read`: One transaction reads data from another transaction before it has committed.
- Durability: After a transaction successfully completes, changes to data persist.

## NoSQL
- Don't organise data in tables.
- More flexible and scalable than SQL databases, designed to overcome the limitation of SQL.
- Mainly handle large-scale data and high-speed workloads.
- Can be scaled horizontally.

### Key-Value Databases
Database stores a collection of key-value pairs and the key serves as a unique identifier.
- Schemaless <br/>
  ```
  Key: 'user:123'
  Value: name=John Doe, age=30, email=johndoe@example.com

  Key: 'product:456'
  Value: name=Widget, price=9.99, description=A useful widget for various purposes.

  Key: 'order:789'
  Value: customer_id=user:123, products=product:456|product:789, total_amount=29.98
  ```
- Example: Redis

### Document Databases
They store data as documents, i.e., JSON.
- Flexible
  ```json
  {
    "field1": {
      "onetype" : [
        {"id": 1, "name":"John Doe"},
        {"id": 2, "name":"Don Joeh"},
      ],
      "othertype": {"id": 2, "company": "ABC"}
      },
      "field2": {
      "list1": [[1,42],[2,2]]
    }
  }
  ```
- Example: MongoDB

### Wide-Column Database
They store data in columns, so each column corresponds to a specific attribute/field of the data.
- Powerful when requiring very large scale: internet search, web messaging systems, timestamp data
  ```
  Row Key: Location_ID (e.g., 'location1', 'location2', etc.)

  Columns:
    - Timestamp1: Temperature1
    - Timestamp2: Temperature2
    - Timestamp3: Temperature3
  ---
  - TimestampN: TemperatureN
  ```
- Example: Cassandra, Google's BigTable.

### Graph databases
They use a graph like structure where each node refers to an entity.
- Powerful when data has complex relationship and interconnectedness.
- Example: Facebook/instagram follow, follower, mutual friends, etc.

### Why we need NoSQL?
Limitation of SQL: Scale & Restrictions (ACID).

But NoSQL can split data and store them on different servers.
- Built to handle large amount of data across multiple nodes from the ground up.

Eventual Consistency
- Leader/follower architecture.
- Among multiple databases, one serves as a primary node.
  - Updates/writes only possible to the primary node.
  - Primary node (`leader`) eventually updates the rest of the nodes (`followers`).
- It's possible that the user retrieves outdated data.

## Replication and Sharding
### Replication
- When a single database cannot handle all incoming requests.
- Replica (`follower`) is hosted on a separate machine/server, kept in sync with the original database (`leader`).
- Leader handles read/write, follower handles read only.

Two replication types: Async vs Sync
- Synchronous Replication: Every write transaction on the leader is immediately replicated on the follower.
  - Ensure consistency, but increase latency because the client will only get feedback once replication is done.
  - High availability.
- Asynchronous Replication: Data replication in delay.
  - Reduce latency, data might be stale until update.

Master-Master Replication
Multiple leaders (=masters) handle write/read transactions, and periodically update to sync each other.
- Useful when data needs to be served in different regions.

### Sharding
When replication alone is insufficient to handle high traffic volume on a single database.
- Divide the database into smaller shards, each hosted on a separate machine/server.
- Each shard contains only a subset of the entire dataset.

Ways to partition data into multiple shards
- Range-based: Data split based on ranges.
- Shard key: Chosen criterion/attribute that determines which shard each data belongs to.
  - ex. first/last name starting with A-L or M-Z.
- Hash (consistent hashing)

Challenges
- Very hard to maintain ACID in sharding SQL: MySQL/PostgreSQL don't inherently support sharding.
- NoSQL, designed with horizontal scaling, is better suited for sharding.

## CAP Theorem
C - Consistency <br/>
A - Availability <br/>
P - Partition Tolerance <br/>

By CAP theorem, at most 2/3 guarantees simultaneously.
- Largely applicable to NoSQL databases.

- Partition Tolerance: Network is partitioned $\rightarrow$ Communication breaks between leader & follower nodes (no update), but still function.
  - Assumed as given in CAP theorem.
- Consistency: Uniformity of data between leader & follower nodes.
  - When system partitioned, clients reading from follower will receive outdated data.
- Availability: Whether system stays operational and can manage requests even amid failures.

Choose availability over consistency when high availability is important.
- ex. Uni learning management system (LMS): crucial to accept the assignment submission.

Choose consistency over availability when data accuracy is important.
- ex. Banking system, healthcare setting

Modern databases aim tunable consistency, balancing between consistency and availability.

### PACELC Theorem
"Given P (a network partition), choose A (availability) or C (consistency). Else, favour Latency or Consistency."

## Object Storage
There's no hierarchy in object storage, as opposed to a file system. Objects are stored in flat address spaces.
- Easier scalability
- Evolved from BLOB (Binary Large Object), commonly store images, videos, and database backups.
- ex. AWS, S3, Google Cloud Storage.

When retrieving data, a network HTTP request is made directly to the object storage to fetch the data.

# Big Data
## Message Queues
Decouple producers (app events) and consumers (app servers), functioning as a buffer for managing surges in data.

When multiple requests don't need to be processed immediately, but can be queued for later handling.

<img width="400" alt="Screenshot 2024-12-20 at 04 23 31" src="https://github.com/user-attachments/assets/e499bd38-e757-4e76-b505-aa1f5b581f01" />

Methods a message queue interacts with the app server.
- Pull-Based Model (app responsible): App server monitors if new message has made $\rightarrow$ If there's one, PULL message (request) from the queue.
  - Increase latency if queue is empty.
- Push-based Model (queue responsible): Queue pushes messages to the server.
  - Possible to overload the server if rate of incoming messages is too high.

When message queue dispatches a message to the server, server sends acknowledgement after processing a message. If queue doesn't receive acknowledgement from server within a specific time frame, queue resends the message.

### Pub/Sub Model
In the context of the message queue in the publisher/subscriber model, pub/sub model go through steps:

1. The publisher dispatches messages to a specific queue or topic. <br/>
2. One or more subscribers listen to the specific queue or topic. <br/>
3. The message broker ensures all messages published to a topic are successfully delivered to all subscribers of that topic. Subscribers process messages independently and at their own pace.

<img width="400" alt="Screenshot 2024-12-20 at 04 19 13" src="https://github.com/user-attachments/assets/38f25192-426a-4e8e-be1d-8bb816c8d17f" />

Benefit of pub/sub
- Able to introduce different API as a subscriber without changing pub/sub architecture.
- Flexible, adaptable system.

Popular message queues: Rabbit MQ, Kafka, GCP Pub/Sub

## MapReduce
MapReduce is a programming model coupled with a specific implementation designed for processing and generating large datasets.

Batch Processing
- Data is processed in substantial groups (batches) and all data is accumulated over a specific period.
- Not real-time, data is already there.
- ex. word counting

Stream Processing
- Real-time.
- Data is processed individually in its raw, unbatched form.
- ex. payment

MapReduce Function and Implementation
- Master Node: Manage the distribution of jobs between worker nodes.
- Worker Nodes: Actual data processing place.
- Map Phase: Data elements from a list of such elements are inputted, one at time, to a function called Mapper, which transforms each element individually into an output data element.
- Shuffle and Sort Phase: Processed data (output) from map phase is aggregated together during this phase.
- Reduce Phase: Produce a final output and write to storage/database.


