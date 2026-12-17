# Time-Based Key-Value Store

## Clarifying Questions

1. Are timestamps monotonically increasing?
2. If multiple calls use the same key and timestamp but different values, does the last write win?
3. How should we handle requests for keys that do not exist?

## Design Approaches

### Constraint : Monotonically Increasing Timestamps

#### Approach 1: Nested HashMaps

```java
Map<String, Map<Long, String>> store;
```

- `get()`: O(N), when searching for the closest timestamp at or before the requested timestamp.

#### Approach 2: HashMap + TreeMap

```java
Map<String, TreeMap<Long, String>> store;
```

- `get()`: O(log N)
- `set()`: O(log N)

#### Approach 3: HashMap + Binary Search

```java
class Pair {
    long timestamp;
    String val;
}

Map<String, List<Pair>> store;
```

Maintain a timestamp-ordered list for each key and use binary search for retrieval.

- `get()`: O(log N)

Here, N is the number of timestamp-value pairs associated with a key.

### Constraint : Out-of-Order Timestamps

Use a `TreeMap` to maintain timestamps in sorted order even when writes arrive out of order.

## Concurrency

### Possible Race Conditions

| Concurrent operations | Potential issue |
| --- | --- |
| Two `set()` calls involving both maps | Lost writes or inconsistent state |
| `set()` and `get()` | Stale reads if synchronization is inadequate |

```java
ConcurrentHashMap<String, ConcurrentSkipListMap<Long, String>> store;
```

- Supports concurrent per-key operations using thread-safe collections.
- Use per-key locking when atomic multi-field updates or custom eviction rules are required.


## Memory Management

### 1. Time to Live (TTL)

- Set a TTL for a key or timestamp-value pair during `set()`.
- Evict expired entries during `get()`, `set()`, or through a background sweeper.

### 2. LRU-Based Eviction

Clarify whether eviction applies to an entire key or individual timestamp-value pairs.

For a defined key capacity:

- Maintain a separate access-ordered `LinkedHashMap`.
- Track the order in which keys are accessed.
- Evict the least recently accessed keys when the size exceeds capacity.

### 3. Background Sweeper

- Perform eviction in batches in the background.
- Keep bulk cleanup off the request path to minimize request latency impact.

## Topics for Further Study

- Differences between `ReentrantLock` and `synchronized`.
- Handling late-arriving events.
- Internals of `LinkedHashMap`.
