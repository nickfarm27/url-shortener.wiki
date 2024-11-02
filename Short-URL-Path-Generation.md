## Overview
The system generates unique, base62-encoded paths for shortened URLs using a centralized counter approach with PostgreSQL.

## Technical Implementation
### Core Components
1. Counter Table: Stores an auto-incrementing counter specifically for URL paths
2. Base62 Encoding: Converts numeric counter values to alphanumeric strings using digits 0-9, A-Z, and a-z
3. Atomic Increments: Uses PostgreSQL's row-level locking to ensure thread-safe counter increments

## How It Works
1. A new Counter record is initialized at 56,800,235,584 (represents "1000000" in base62)
2. When creating a new shortened URL:
  - The counter is atomically incremented
  - The new value is converted to base62
  - Uniqueness is verified before saving

## Limitations
1. Single Point of Failure: Relies on a single counter record
2. Sequential Numbers: Makes URL patterns predictable

## Workarounds
1. Single Point of Failure: Implement a distributed counter using Apache ZooKeeper. This distributes the counting across multiple nodes in a ZooKeeper ensemble, providing high availability and eliminating the single database counter bottleneck.
2. Sequential Numbers: 
  - Increment the counter by a random number (e.g. between 1-1000). However, this reduces the total number of paths that can be created with just 7 characters. 
  - Append a random string suffix made up of base62 characters. However, this would increase the length of the short path.

## Benefits
1. Collision Handling: Implementation includes a retry loop if a collision occurs. This allows custom paths to be supported.
2. Row-Level Locking: Prevents race conditions in high-concurrency scenarios when incrementing the counter
3. High Capacity with the Shortest Length: Allows almost up to 3.5 trillion paths (62**7) to be created using only 7 characters
4. Simple Implementation: Easy to maintain and debug
