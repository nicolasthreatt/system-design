# Caching

## Overview

- Store a copy of frequently accessed data for faster reads
- Reduce repeated database queries and expensive calculations
- Cached data can become stale when the original changes
- Avoid caching until it's needed
- **Example**:
  - Cache a product price for browsing and check the current price at checkout

## Cache Hits and Misses

- Cache Hit
  - The cache contains the requested value
  - Return it without querying the database
- Cache Miss
  - The cache has no usable value for the key
  - Fetch the value from the database and cache it for the next request
- **Example**:
  - A browser requests a product price

    ```mermaid
    flowchart LR
        Client["Browser"] --> Gateway["API Gateway"]
        Gateway --> Service["Product Service"]
        Service -->|Check price| Cache["Redis Cache"]
        Service -->|On a miss| DB["Database"]
    ```
  - On a hit, the service returns the price from Redis
  - On a miss, the service reads the price from a database and stores it in Redis
- Cache Hit Rate
  - `hits / (hits + misses) × 100`
  - **Example**:
    - 80 hits and 20 misses give an 80% hit rate

## Cache Locations

- Browser
  - Reuse HTTP responses based on headers such as `Cache-Control`
  - **Example**: Reuse the site's logo when navigating between pages
- CDN (Content Delivery Network)
  - Serve cached content from a location near the user
  - **Example**:
    - A Chicago server serves a product image to nearby shoppers
- In-Memory Cache
  - Store data inside one application process
  - A global Python dictionary can be enough for a small set of rarely changing values

    - Requests handled by the same process reuse the dictionary
    - Lookups stay in memory and avoid a network call
  - **Example**:

    - Cache product category names by ID

      ```python
      category_cache = {}

      def get_category_name(category_id):
          if category_id not in category_cache:
              category_cache[category_id] = load_category_name(category_id)
          return category_cache[category_id]
      ```

      - `load_category_name()` reads from the database on a cache miss
  - Each process keeps its own copy and loses it on restart
  - A dictionary needs explicit cleanup or refresh logic
- Shared Cache
  - Let multiple application instances use the same cached data
  - **Example**:
    - One API server caches a price in Redis and another reads it

## Redis

- An in-memory data store often used as a shared cache
- Store each value under a key that identifies the data

  - **Example**: `product:42:price_cents` stores the price of product 42 in cents
- Common Commands

  - `SET` stores a value
  - `GET` retrieves a value
  - `TTL` returns the remaining lifetime in seconds
  - `DEL` removes a key
- **Example**: Cache a price of $19.99 for 60 seconds

  ```redis
  SET product:42:price_cents 1999 EX 60
  GET product:42:price_cents
  TTL product:42:price_cents
  ```

## Expiration, Invalidation, and Eviction

- Expiration
  - TTL (Time to Live) sets how long a cached entry stays valid
  - A shorter TTL reduces the time stale data can be served
  - A longer TTL can reduce database reads
- Invalidation
  - Remove a cached entry when the original data changes
  - **Example**:
    - After saving a new price, run `DEL product:42:price_cents`
- Eviction
  - Remove entries to free space when the cache reaches its memory limit
  - **LRU (Least Recently Used)** favors removing entries accessed longest ago
    - **Example**:
      - Product 42 was last read 10 minutes ago
      - Product 7 was read 1 minute ago
      - LRU favors evicting product 42 because it was read less recently
  - **LFU (Least Frequently Used)** favors removing entries accessed less often
    - **Example**:
      - Product 42 was read 100 times today
      - Product 7 was read once
      - LFU favors evicting product 7 because it was read less often

## Caching Strategies

- Cache-Aside

  - The application checks the cache first
  - On a miss, the application reads from the database and fills the cache
  - **Example**: If Redis has no price for product 42, the app reads it from the database and stores it in Redis

    ```python
    # The app handles the cache miss.
    def get_price(product_id):
        key = f"product:{product_id}:price_cents"
        price = redis.get(key)
        if price is None:
            price = database.get_price(product_id)
            redis.set(key, price, ex=60)
        return int(price)

    price = get_price(42)
    ```

    ```mermaid
    flowchart TD
        A["Read product price"] --> B{"Price in Redis?"}
        B -->|Hit| C["Return price"]
        B -->|Miss| D["Read price from database"]
        D --> E["Cache price for 60 seconds"]
        E --> C
    ```
- Read-Through

  - The cache loads missing data from the database for the application
  - **Example**: If the price of product 42 is missing, the cache fetches it from the database and returns it to the app

    ```python
    # The cache layer handles the cache miss.
    class PriceCache:
        def get(self, product_id):
            key = f"product:{product_id}:price_cents"
            price = redis.get(key)
            if price is None:
                price = database.get_price(product_id)
                redis.set(key, price, ex=60)
            return int(price)

    # The app only asks the cache for the price.
    price_cache = PriceCache()
    price = price_cache.get(42)
    ```

    ```mermaid
    sequenceDiagram
        participant App
        participant Cache
        participant Database
        App->>Cache: Get price
        opt Cache miss
            Cache->>Database: Read price
            Database-->>Cache: Return price
            Cache->>Cache: Store price
        end
        Cache-->>App: Return price
    ```
- Write-Through

  - The write updates the cache and database before returning success
  - **Example**: Update the price of product 42

    ```python
    class PriceCache:
        def set(self, product_id, price):
            database.set_price(product_id, price)
            redis.set(f"product:{product_id}:price_cents", price, ex=60)

    # The app waits for both writes to finish.
    price_cache = PriceCache()
    price_cache.set(42, 2499)
    ```

    ```mermaid
    sequenceDiagram
        participant App
        participant Cache
        participant Database
        App->>Cache: Set new price
        Cache->>Database: Save price
        Database-->>Cache: Confirm write
        Cache->>Cache: Update cached price
        Cache-->>App: Success
    ```
- Write-Behind

  - The cache accepts the write and saves it to the database later
  - Pending writes can be lost if the cache fails before saving them
  - **Example**: Update the price of product 42

    ```python
    from queue import Queue

    pending_writes = Queue()

    class PriceCache:
        def set(self, product_id, price):
            redis.set(f"product:{product_id}:price_cents", price, ex=60)
            pending_writes.put((product_id, price))

    # The app returns after the cache update and queue entry.
    price_cache = PriceCache()
    price_cache.set(42, 2499)

    # A background worker calls this function later.
    def save_next_price():
        product_id, price = pending_writes.get()
        database.set_price(product_id, price)
    ```

    ```mermaid
    sequenceDiagram
        participant App
        participant Cache
        participant Database
        App->>Cache: Set new price
        Cache->>Cache: Update cached price
        Cache-->>App: Success
        Note over Cache,Database: Later
        Cache->>Database: Save price
        Database-->>Cache: Confirm write
    ```

## Common Problems

- Cache Stampede
  - Many requests miss the same expired key and query the database at once
  - Let one request refresh the entry while the others wait
  - **Example**:
    - 100 shoppers request product 42's price just as the cached price expires
    - All 100 requests miss and could each query the database
    - One request fetches the price and caches it in Redis
    - The other 99 wait and read the refreshed price from Redis
- Hot Key
  - One popular key receives a large share of traffic
  - **Example**:
    - A flash sale sends thousands of requests for the same product
- Cache Outage
  - Requests can fall back to the database
  - Limit fallback traffic to avoid overwhelming the database
