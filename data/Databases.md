# Databases

## Choosing a Database

- Start with the queries the application needs to run
  - Look up a session by ID
  - Find a user's recent orders
  - Find friends of friends
- Identify which writes must succeed or fail together
- Estimate read volume, write volume, and data growth
- Decide how much stale data the application can tolerate
  - **Example**:
    - A product description can be a few seconds old, but checkout needs an accurate inventory count

## Database Types

### Relational Databases (SQL)

- Store data in tables with rows and columns
- Enforce a schema and constraints
- Use SQL (Structured Query Language) to query data
- Use joins to combine related rows across tables
- Best For
  - Financial transactions
  - Inventory
  - Bookings
- Tradeoffs
  - Schema changes may require migrations
  - Joins and transactions across shards add coordination
- Systems
  - PostgreSQL
    - Open-source database that supports custom data types and extensions
    - Can query JSON documents alongside regular table columns
    - Use when you need to filter by both table columns and JSON fields
      - **Example**: Find size 10 shoes under $100 using a price column and a JSON size field
    - Django recommends PostgreSQL for production applications
  - MySQL
    - Open-source database commonly used for web applications
    - Its default storage engine, InnoDB, supports transactions and row-level locks
    - Use when deploying a web app built for MySQL
      - **Example**: A WordPress blog stores posts and comments in MySQL
  - Oracle Database
    - Oracle Real Application Clusters (RAC) lets multiple servers share one database
    - **Example**: If one server fails, a bank can process new transfers on another
  - SQL Server
    - Microsoft's relational database
    - Uses Transact-SQL (T-SQL) to query data and write stored procedures
    - Use when your application relies on existing T-SQL stored procedures
      - **Example**: A payroll app calls a T-SQL stored procedure to calculate each employee's pay
  - SQLite
    - Stores the database in a local file without a separate database server
    - Django uses SQLite by default for new projects
    - Use when learning Django or building a quick prototype
- **Example**:
  - Find each customer's name and order amount

    ```sql
    SELECT users.name, orders.amount
    FROM users
    JOIN orders ON users.id = orders.user_id;
    ```

### Document Databases (NoSQL)

- Store related fields together in documents, often as JSON or BSON
- Support nested objects and arrays
- Allow documents in the same collection to have different fields
- Best For
  - User profiles
  - Content management
  - Event data
- Tradeoffs
  - Embedding related data can duplicate it across documents
  - Queries across collections can be more complex
- Systems
  - MongoDB
    - Use when documents in the same collection need different fields
    - **Example**: A user profile can include a bio and social links, while another has only a name and email
  - Cloud Firestore
    - Use when a web or mobile app needs real-time updates across devices
    - **Example**: A shared shopping list updates on both phones when one person adds an item
- **Example**:
  - Find users older than 25 in MongoDB

    ```javascript
    db.users.find({ age: { $gt: 25 } })
    ```

### Key-Value Stores

- Store a value under a unique key
- Optimize for fast lookups by key
- Best For
  - Caching
  - Sessions
  - Feature flags
- Tradeoffs
  - Searching by a field inside a value may require a separate index
  - Applications often manage relationships between keys
- Systems
  - Redis
    - Use for fast, in-memory lookups of frequently accessed data
    - **Example**: Look up a user's session by ID on each request
  - Amazon DynamoDB
    - Use when you need to store data durably and look it up by key without managing servers
    - **Example**: Retrieve an order by its order ID
- **Example**:
  - Retrieve a cached user profile in Redis

    ```redis
    GET user:12345
    ```

### Wide-Column Databases

- Group rows by a partition key
- Design tables around the queries the application runs most often
- Best For
  - High-volume writes
  - Device readings
  - Event histories
- Tradeoffs
  - Supporting a new query may require another table
  - A single busy partition can become a bottleneck
- Systems
  - Apache Cassandra
    - Use when you need to handle frequent writes across multiple regions
    - **Example**: Collect sensor readings from thousands of devices across the US and Europe
  - Apache HBase
    - Use when you need to read or update individual rows in a large Hadoop dataset
    - **Example**: Look up a customer's latest account balance by account ID
- **Example**: Group readings by device and day to fetch one device's readings for a given day

### Graph Databases

- Store entities as nodes and relationships as edges
- Follow edges to find connections between nodes
- Cypher is a query language for graph databases that matches patterns of nodes and relationships
- Best For
  - Social networks
  - Recommendations
  - Fraud detection
- Tradeoffs
  - Traversals can become expensive when each node has many connections
- Systems
  - Neo4j
    - Use when you need to find patterns across several relationships using Cypher
    - **Example**: Suggest friends by finding people who share a mutual friend
  - Amazon Neptune
    - Use when you want AWS to manage the graph database and its backups
    - **Example**: Flag accounts for fraud review when they share a device with a known fraudulent account
- **Example**: Find Alice's friends in Cypher

  ```cypher
  MATCH (a:Person)-[:FRIEND]->(b:Person)
  WHERE a.name = 'Alice'
  RETURN b.name;
  ```

## Keys and Relationships

- Primary Key
  - Uniquely identifies a row
  - **Example**: `users.id`
- Foreign Key
  - References a key in another table
  - Prevents a row from referencing a missing record
  - **Example**: `orders.user_id` references `users.id`
- Composite Key
  - Combines two or more columns to identify a row
  - **Example**: `(order_id, product_id)` identifies a product in an order
- Partition Key
  - Determines which partition stores a record
  - Choose a key that spreads traffic across partitions

## Transactions

- Group related operations into one unit of work
- `COMMIT` saves the changes
- `ROLLBACK` cancels uncommitted changes
- **Example**: Transfer money by debiting one account and crediting another in the same transaction
- ACID
  - ***Atomicity*** means all changes succeed or all roll back
  - ***Consistency*** means a transaction preserves rules such as valid foreign keys
  - ***Isolation*** controls what concurrent transactions can see
  - ***Durability*** means committed changes survive a crash

## Normalization and Denormalization

- Normalization
  - Split data into related tables, such as users and orders
  - Store each fact in one place to reduce duplication
  - Link tables using foreign keys
  - **Example**: Sam places three orders
    - Store the customer's name once in `users`
    - Each order points to the same user through `orders.user_id`
    - If the customer changes their name, update one row in `users`

      ```mermaid
      flowchart LR
          O1["Order 101"] -->|user_id| U["User 42 · Sam"]
          O2["Order 102"] -->|user_id| U
          O3["Order 103"] -->|user_id| U
      ```

  - Tradeoff
    - You may need a join to read the customer's name and order details together
- Denormalization
  - Duplicate or combine data to simplify common reads
  - **Example**: Store a copy of Sam's current name in each order
    - Read the order and customer name together without a join

      ```mermaid
      flowchart LR
          U["User 42 · Sam"] --> O1["Order 101 · Sam"]
          U --> O2["Order 102 · Sam"]
          U --> O3["Order 103 · Sam"]
      ```

  - Tradeoff
    - If Sam changes their name, update all three copies to keep them in sync

## Indexing Strategy

- An index helps the database find matching rows without scanning the entire table
  - Think of it like a book index that points you to the right pages
  - A database index stores column values and references to the matching rows
  - **Example**: Find a user by email
    - The database looks up the email in the index on `users.email`
    - It follows the reference to read the user's row
- Common Index Types
  - B-tree
    - Supports equality lookups, range queries, and sorting
    - **Example**: Find products priced between $25 and $50, sorted by price
  - Hash
    - Supports equality lookups
    - **Example**: Find a user whose email exactly matches `sam@example.com`
  - Full-text
    - Finds words and phrases in documents
    - **Example**: Find articles that contain the phrase "system design"
  - Geospatial
    - Finds locations within a given area
    - **Example**: Find stores within five miles of a shopper's location
- Composite Index
  - Indexes multiple columns together
  - Column order matters for B-tree indexes
  - **Example**: Find a user's most recent orders
    - The index groups orders by user, then sorts each user's orders by date
    - The database can jump to user 42 and read the newest 10 orders first

      ```sql
      CREATE INDEX idx_orders_user_created ON orders (user_id, created_at);

      SELECT id, amount
      FROM orders
      WHERE user_id = 42
      ORDER BY created_at DESC
      LIMIT 10;
      ```

- Best Practices
  - Index columns used in frequent queries
  - Use `EXPLAIN` to check how the database runs a query
  - Monitor slow queries and index size
  - Avoid unnecessary indexes because each one adds storage and write overhead
  - Rebuild indexes when needed

## Partitioning

- A partition is a subset of a table's rows stored as a separate group
- Partitioning splits a table into groups based on a partition key
- Partitions can live on the same database server or across multiple servers
- **Example**: Split an `orders` table into monthly partitions
  - Use `created_at` as the partition key
  - A query for January orders can skip the other months

    ```mermaid
    flowchart LR
        subgraph Before["Before partitioning"]
            direction TB
            Q1["Find January orders"] --> Orders["orders table · All months"]
        end

        subgraph After["After partitioning · One database server"]
            direction TB
            Q2["Find January orders"] --> Jan["January partition"]
            Feb["February partition"]
            Mar["March partition"]
        end

        Before -->|Split by created_at| After
    ```

## Sharding

- Sharding is a form of partitioning that spreads data across database nodes
  - A database node is a server running database software
  - In the example below, each node stores one shard and handles its reads and writes
- Distribute storage and request traffic across those nodes
- Each shard holds a subset of the data
- A shard key determines where to route reads and writes
- **Example**: Distribute inventory across four shards numbered 0 through 3
  - Use `product_id` as the shard key
  - Calculate the shard with `product_id % 4`
  - Product 42 belongs on shard 2 because `42 % 4 = 2`

    ```mermaid
    flowchart TD
        Router["Route by product_id % 4"]
        Router -->|0| S0["Server A · Shard 0"]
        Router -->|1| S1["Server B · Shard 1"]
        Router -->|2 for product 42| S2["Server C · Shard 2"]
        Router -->|3| S3["Server D · Shard 3"]
    ```

  - A purchase updates the inventory count on shard 2
  - After the update commits, the app invalidates `product:42:inventory` in Redis
  - The app sends the new count to shoppers through Server-Sent Events (SSE)
- Hot Shard
  - A popular product can overload one shard while others sit idle
    - **Example**: Every purchase of product 42 during a flash sale writes to shard 2
  - Possible Fixes
    - Cache frequent reads in Redis when slightly stale data is acceptable
    - Spread writes by splitting a popular product's inventory across shards
      - **Example**: Allocate 25 of 100 units to each of four shards
      - Route each purchase to a stock pool using both the product ID and the pool ID
      - Each shard can sell only the units it was allocated

## Replication

- Keep copies of the same data on multiple nodes
- Read Replicas
  - Serve read traffic to reduce load on the primary database
  - Replication lag can make recent writes temporarily invisible
  - **Example**: Read from the primary immediately after a user changes their profile
- Failover
  - Promote a replica when the primary fails
  - Check for missing writes before switching traffic

## Change Data Capture (CDC)

- Capture inserts, updates, and deletes as events
- Send changes to other systems through a queue or event stream
- Use Cases
  - Update a data warehouse or search index
  - Keep a cache or another service's data in sync
  - Record changes for auditing
- Common Tools
  - Capture Changes
    - Debezium
    - Flink CDC
    - AWS DMS
    - Oracle GoldenGate
    - Databricks Lakeflow Connect
      - Captures changes from supported databases and applies them to Delta tables
  - Process Changes
    - Apache Spark Structured Streaming
      - Reads and transforms CDC events from sources like Kafka
    - Databricks AUTO CDC
      - Applies changes from an existing feed and can keep a history of each record
- **Example**: Stream MySQL changes to Kafka for analytics

  ```mermaid
  flowchart LR
      DB["MySQL"] -->|Binary log| CDC["Debezium"]
      CDC -->|Change events| Kafka["Kafka"]
      Kafka --> Spark["Spark Structured Streaming"]
      Spark --> Warehouse["Data warehouse"]
  ```

- Best Practices
  - Monitor how far consumers lag behind the source
  - Handle schema changes and duplicate events
  - Keep enough event history to replay missed changes

## Backup and Recovery

- Automate backups and test restores regularly
- Backup Strategies
  - Full
    - Copy the entire database
  - Incremental
    - Copy changes since the most recent backup
  - Differential
    - Copy changes since the last full backup
- Point-in-Time Recovery (PITR)
  - Restore a backup and replay transaction logs up to a chosen time
  - **Example**: Recover to just before an accidental deletion
- Recovery Targets
  - Recovery Point Objective (RPO)
    - How much recent data can the system afford to lose?
    - **Example**: At most five minutes of writes
  - Recovery Time Objective (RTO)
    - How quickly must the service recover?
    - **Example**: Restore service within 30 minutes
- Disaster Recovery
  - Keep backups in a separate region
  - Test regional failover and measure recovery time
  - Keep independent backups because replicas can also receive accidental deletes
