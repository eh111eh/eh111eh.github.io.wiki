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
- Memory: GBs/MBs (), Speed: 10-100 times faster than disk.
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


# APIs

# Caching

# Proxies

# Storage

# Big Data