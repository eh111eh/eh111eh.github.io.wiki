# Background
## Computer Architecture
1 Byte = 8 bits (0 or 1)
<img width="470" alt="Screenshot 2024-12-18 at 20 02 42" src="https://github.com/user-attachments/assets/3fc8e67b-3b4b-4d91-a8b6-228330cf92e1" />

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


# Networking

# APIs

# Caching

# Proxies

# Storage

# Big Data