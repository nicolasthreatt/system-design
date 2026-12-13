# System Design Fundamentals

## Scaling

- Handle increased load
    - Horizontal Scaling (scale out)
      - Add machines, database nodes, or workers
      - Use when requests or jobs can run across multiple machines
      - Improves fault tolerance and availability
      - Often uses sharding or consistent hashing
      - Common in cloud systems
      - **Example**: Add API servers when traffic grows
    - Vertical Scaling (scale up)
      - Add CPU, memory, or disk to one machine
      - Use when the workload can still fit on one larger machine
      - Simple to start
      - Limited by hardware and cost
      - Can leave a single point of failure
      - **Example**: Add RAM to a database server so it can cache more data
- Best Practices
  - Measure before scaling
  - Fix design bottlenecks before adding capacity
  - Use autoscaling when appropriate

## Work Distribution

- Route work to the right machines
- Load balancing
  - Distributes incoming requests
  - Prevents overload and improves availability
  - Common Strategies
    - **Round Robin** - Send each request to the next server in rotation
    - **Least Connections** - Send new work to the server with the fewest active connections
    - **Hash-Based** - Hash a key, such as a user ID, to consistently select a server
    - **Weighted Routing** - Give servers with higher weights a larger share of traffic
- Asynchronous processing
  - Use queues for background jobs
  - Decouples producers and consumers
  - Improves resilience
- Best Practices
  - Distribute load evenly
  - Detect hotspots early
  - Support graceful degradation
  - Use retries with backoff

## Data Distribution

- Decide where and how data is stored
- Shared database
  - All nodes read and write to the same database
  - Simple, but can become a bottleneck
  - May require database scaling
- Partitioning
  - Split a dataset into smaller groups, such as orders by month
  - Partitions can live on the same node or across multiple nodes
- Sharding
  - Distribute partitions across nodes so each node handles part of the data
  - Helps scale storage and request traffic
- Replication
  - Maintain multiple copies
  - Improves availability and supports failover
- Geographic partitioning
  - Partition by region
  - Can reduce latency and support regional requirements
  - **Example**: US, EU, and APAC shards
- Challenges
  - Race conditions
  - Data consistency
  - Synchronization
  - Network latency
- Best Practices
  - Minimize cross-node communication
  - Keep fan-out small
  - Use distributed locks carefully
  - Use eventual consistency when suitable

## CAP Theorem

- A network partition occurs when some nodes cannot communicate with others
- Consistency (C)
  - Reads see the latest completed write across replicas
- Availability (A)
  - Every valid request to a healthy node eventually succeeds
- Partition tolerance (P)
  - The system can handle a loss of communication between nodes
- During a partition, the system cannot guarantee both consistency and availability
  - Prioritize Consistency (CP)
    - Reject or delay requests that cannot be served consistently
    - **Example**: Decline a withdrawal if the current balance cannot be verified
  - Prioritize Availability (AP)
    - Keep serving requests even if replicas temporarily hold different values
    - **Example**: Show product details from a local replica during the partition

## Concurrency

- Multiple tasks make progress over the same period
- Parallelism means tasks execute at the same instant
- Processes
  - Run in separate memory spaces
  - Exchange data through mechanisms like pipes or sockets
  - **Example**: Separate worker processes run CPU-heavy jobs
- Threads
  - Run within a process and share its memory
  - Coordinate access when updating shared data
  - **Example**: Server threads handle multiple requests

```mermaid
flowchart LR
    subgraph server["Process A"]
        T1["Thread 1"] --> A["Process A memory"]
        T2["Thread 2"] --> A
    end

    subgraph worker["Process B"]
        T3["Thread 1"] --> B["Process B memory"]
    end

    server -->|Pipe or socket| worker
```

## Locking

- Coordinate access to shared resources
- Lock Types
  - Operating system locks
    - **Example**: File lock to coordinate writes from separate processes
  - Application locks
    - **Example**: Mutex to protect a map shared by threads
    - A mutex (mutual exclusion lock) lets one thread at a time run a protected block of code
  - Database locks
    - **Example**: Row lock while updating an inventory count
  - Distributed locks
    - **Example**: Lease to coordinate which worker runs a scheduled job
- Key Considerations
  - Granularity
    - Lock the smallest practical unit
    - Avoid global locks
  - Duration
    - Hold locks briefly
    - Minimize critical sections
  - Alternatives
    - Use optimistic locking with version numbers or timestamps
      - Works well when conflicting updates are rare
- Common Problems
  - Race conditions
  - Deadlocks
  - Starvation
- Best Practices
  - Use transactions
  - Avoid nested locks
  - Add timeouts

## Indexing

- A database index is a separate data structure that helps find rows by column values
  - **Example**: An index on `users.email` can look up a user by email without checking every row

    ```python
    import sqlite3

    db = sqlite3.connect(":memory:")
    db.execute("CREATE TABLE users (name TEXT, email TEXT)")
    db.execute("INSERT INTO users VALUES ('Sam', 'sam@example.com')")

    # Use EXPLAIN QUERY PLAN to compare a lookup before and after adding the index.
    plan = "EXPLAIN QUERY PLAN SELECT name FROM users WHERE email = ?"
    email = ("sam@example.com",)

    print(db.execute(plan, email).fetchone()[3])  # SCAN users

    db.execute("CREATE INDEX idx_users_email ON users (email)")
    print(db.execute(plan, email).fetchone()[3])  # SEARCH users USING INDEX idx_users_email
    db.close()
    ```

- Purpose
  - Speed up queries by avoiding full table scans when an index can locate matching rows
  - Support filtering and sorting on indexed columns
- Basic Index Types
  - **Hash Index**: Fast equality lookups
  - **B-tree Index**: Efficient lookups and range queries
- Specialized Indexes
  - Geospatial
    - Find nearby locations, such as stores within five miles
  - Full-text
    - Find documents that contain a word or phrase
  - Vector
    - Find similar items by comparing embeddings
  - Time-series
    - Find timestamped records in a time range, such as the last hour of metrics
- External Search Indexes
  - Elasticsearch
  - OpenSearch
  - Solr
- Example Flow

  ```text
  Primary database -> CDC -> Search index
  ```

- Best Practices
  - Index fields used in queries
  - Avoid over-indexing
    - Takes up storage
    - Can slow writes because the database must keep them up to date
  - Monitor index size
  - Rebuild only when needed

## Communication Protocols

- Define how systems communicate
- Internal Communication
  - HTTP (Hypertext Transfer Protocol)
    - A client sends a request and the server returns a response
    - Each request can be understood on its own
  - gRPC (gRPC Remote Procedure Calls)
    - A client calls a method on another service
    - The service defines the types of requests and responses
    - Supports single responses and streams of messages
    - Often used between microservices
- External Communication
  - REST (Representational State Transfer)
    - Organizes an API around resources, usually accessed with HTTP methods
    - **Example**: `GET /users/42` retrieves a user
  - Long polling
    - The server holds the request until an update is available or it times out
    - The client sends another request after each response
  - Server-Sent Events (SSE)
    - The server streams updates to the client over one open HTTP connection
    - **Example**: Show progress on a background job
  - WebSockets
    - The client and server can both send messages over the same open connection (full-duplex)
    - With HTTP/1.1, a handshake upgrades the connection to WebSocket
    - Useful for real-time apps such as chat, gaming, and trading
- Best Practices
  - Prefer stateless protocols when suitable
  - Centralize shared state
  - Handle disconnects
  - Use heartbeats when needed

## Security

- Authentication and authorization
  - ***Authentication*** verifies who is making the request
  - ***Authorization*** checks what the caller is allowed to do
  - Common mechanisms
    - OAuth 2.0
      - Lets an app get an access token with limited permissions
    - JWT (JSON Web Token)
      - A token format that carries claims such as a caller ID and expiration time
    - API keys
      - Identify a calling application or project for access control or usage tracking
    - IAM (Identity and Access Management) roles
      - Grant a set of permissions that a user or service can assume
- Encryption
  - TLS for data in transit
  - Encryption at rest
  - Key rotation
- Data Protection
  - Least privilege
  - Field-level masking
  - Audit logging
- Best Practices
  - Check permissions on every protected request
  - Use API gateways where appropriate
  - Rotate secrets
  - Validate inputs
  - Protect internal services

## Monitoring

- Tracks known signals and alerts when they indicate a problem
- Use dashboards to track user-facing metrics like latency and error rate
- Define a ***service level indicator (SLI)*** and a ***service level objective (SLO)***
  - **Example**: The ***SLI*** is the share of checkout requests that finish under 300 ms
  - **Example**: The ***SLO*** is at least 99% of checkout requests under 300 ms over 30 days
- Alert on symptoms users experience, such as a spike in failed requests
- Avoid alert fatigue

## Observability

- Helps explain what happened and why using metrics, logs, and traces
- Metrics
  - Numeric measurements tracked over time
  - Infrastructure Metrics
    - CPU, memory, disk, and network usage
  - Service Metrics
    - Latency measures how long requests take
    - Error rate measures the share of requests that fail
    - Throughput measures work completed per unit of time
    - Saturation measures how close a resource is to its capacity
  - Application Metrics
    - Active users
    - Sessions
    - Business metrics
- Logging
  - Record individual events, such as errors and completed requests
  - Collect structured logs in one place so fields are easy to search
  - Use correlation IDs to find log entries for the same request
- Tracing
  - Follow a request across services and see how long each step took
  - **Example**: Trace a slow checkout request to see which downstream service took the most time

## Reliability and Resilience

- Design for failure
- Techniques
  - Retries with backoff
  - Timeouts
  - Circuit breakers
  - Bulkheads
  - Failover
- Disaster Recovery
  - Backups
  - Multi-region deployments
  - Runbooks
- Best Practices
  - Assume components can fail
  - Test failover regularly
  - Automate recovery

## Design Checklist

- Can the system scale horizontally?
- Is data partitioned appropriately?
- Are failures handled?
- Is security enforced?
- Is monitoring in place?
- Are APIs documented?
- Is performance measured?
