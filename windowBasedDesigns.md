# Hit Counter, Rate Limiter and Event Processing

## Window-Style Problems

Examples: Hit Counter and Rate Limiter.

Prefer a queue for window-based problems when timestamps are already monotonically increasing, because expired entries can be removed efficiently from the front.

## Hit Counter

### Clarifying Questions

1. Are timestamps monotonically increasing?
2. Which window boundary is inclusive: `(t - window, t]` or `[t - window, t)`?
3. Can multiple calls happen at the same timestamp?

### Approach 1: Queue of Timestamps

```java
Queue<Long> timestamps = new ArrayDeque<>();
```

- Store each hit as a separate timestamp.
- Evict expired timestamps in both `hit()` and `getHits()` for accuracy and memory management.
- Evicting `k` timestamps takes `O(k)` time.

### Approach 2: Deque of Timestamp-Frequency Pairs

```java
record Pair(long timestamp, int frequency) {}
Deque<Pair> hits = new ArrayDeque<>();
```

- Coalesce multiple hits at the same timestamp into one entry.
- Prefer this approach when many hits share a timestamp.
- Evict all hits associated with one timestamp in `O(1)` time by removing its pair.
- Evicting `k` distinct timestamp groups takes `O(k)` time.

**Timestamp granularity:** Prefer approach 2 when moving from seconds to milliseconds. However, finer granularity alone generally reduces the number of hits sharing a timestamp at a fixed event rate. The benefit depends on actual event density per timestamp.

## Idle Key Eviction

Maintain `lastActiveTs` for each key and update it on every relevant call.

```java
if (currTs - lastActiveTs >= idleTimeout) {
    // Evict the expired key.
}
```

Other options include LRU eviction with a capacity constraint and a background sweeper.

## Logger Rate Limiter

### Approach: Queue + Set

```java
record MessageEntry(String message, long timestamp) {}
Queue<MessageEntry> evictionQueue = new ArrayDeque<>();
Set<String> messages = new HashSet<>();
```

- Queue: maintains timestamp order for eviction.
- Set: provides fast message membership lookup.

**Best practice:** Decouple the lookup data structure from the eviction data structure to achieve faster lookups.

