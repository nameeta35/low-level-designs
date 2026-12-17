## Design Techniques

- Already monotonic data: consider binary search or a deque, depending on the operation.
- When sorted order is required but events arrive out of order, consider a `TreeMap`.
- For mass eviction, consider duplicate coalescing where applicable.
- Trading additional memory for faster lookups can be worthwhile.
  
## Event Processing Semantics

Consider:

- Monotonic versus out-of-order timestamps.
- Multiple events at the same timestamp.
- Late-arriving events.

### Late Event Handling

Track the maximum observed event timestamp and define a maximum allowed delay.

```java
curr = Math.max(curr, ts);
long maxAllowedDelay = 5;

if (curr - ts > maxAllowedDelay) {
    // Event is too late.
} else {
    // Evaluate the event using window logic.
}
```

The notes refer to `curr` as a watermark. More precisely, in this simplified bounded-delay model, `curr` is the maximum observed timestamp and `curr - maxAllowedDelay` is the lateness cutoff (a watermark-like boundary).

**State update:** For latest-timestamp state, only save a newer timestamp so a late event never overwrites a more recent timestamp.

## Memory Management Strategies

| Strategy | Purpose |
| --- | --- |
| TTL | Evict entries after their expiration time. |
| Idle timeout | Evict keys after a period of inactivity. |
| LRU + capacity constraint | Evict least recently used keys when capacity is exceeded. |
| Background sweeper | Perform cleanup outside the request path. |

### Synchronized vs. ReentrantLock

Default to `synchronized` for simple locking requirements because the lock is automatically released when the synchronized block exits.

Choose `ReentrantLock` when you need:

- Non-blocking lock acquisition using `tryLock()`.
- Bounded waiting using `tryLock(100, TimeUnit.MILLISECONDS)`.
- Interruptible waiting.

## LinkedHashMap for LRU Eviction

`LinkedHashMap` combines a hash map with a doubly linked list. It is not thread-safe.

- Pass `accessOrder = true` to the constructor to maintain access order.
- Override `removeEldestEntry()` to enforce a capacity constraint.

```java
Map<String, String> cache = new LinkedHashMap<String, String>(16, 0.75f, true) {
    @Override
    protected boolean removeEldestEntry(Map.Entry<String, String> eldest) {
        return size() > 100;
    }
};
```
## Hash Collisions and Time Complexity

When multiple keys land in the same HashMap bucket due to hash collisions, the bucket initially uses a linked list. In Java 8+, it can convert to a red-black tree around the treeification threshold of 8 entries, provided the table capacity is at least 64.

- Tree-based bucket lookup: typically `O(log B)`, where `B` is the number of entries in that bucket.
- Linked-list bucket lookup: `O(B)`.

