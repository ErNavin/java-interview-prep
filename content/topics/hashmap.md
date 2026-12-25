---
title: "How HashMap works"
description: "Buckets, collisions and resizing."
weight: 1
---
A `HashMap` uses the key's hash to pick a bucket. Keys in the same bucket are told apart with `equals()`.

```java
Map<String, Integer> counts = new HashMap<>();
for (String word : List.of("a", "b", "a")) {
    counts.merge(word, 1, Integer::sum);
}
System.out.println(counts); // {a=2, b=1}
```

## Common mistake

Changing a field used by `hashCode()` after the object is used as a key. The lookup can then fail.

## Interview questions

1. Why must equal objects have equal hash codes?
2. When does a bucket become a tree?
3. Is `HashMap` thread-safe?
