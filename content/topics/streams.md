---
title: "Streams and lazy evaluation"
description: "Why nothing runs until a terminal operation."
weight: 2
---
Intermediate operations such as `filter` and `map` only describe the work. A terminal operation such as `toList` runs it.

```java
List<String> names = Stream.of("Asha", "Ben", "Anil")
        .filter(n -> n.startsWith("A"))
        .map(String::toUpperCase)
        .toList(); // [ASHA, ANIL]
```

## Common mistake

Reusing a stream after a terminal operation, which throws `IllegalStateException`.

## Interview questions

1. What is the difference between `map` and `flatMap`?
2. What does short-circuiting mean?
3. When would you avoid parallel streams?
