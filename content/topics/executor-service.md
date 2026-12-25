---
title: "ExecutorService and thread pools"
description: "Run tasks without managing threads yourself."
weight: 8
---
An `ExecutorService` queues tasks and runs them on its threads. From Java 19, try-with-resources closes it and waits for the tasks.

```java
try (ExecutorService pool = Executors.newFixedThreadPool(4)) {
    Future<Integer> result = pool.submit(() -> 6 * 7);
    System.out.println(result.get()); // 42
}
// get() throws InterruptedException and ExecutionException
```

## Common mistake

On older Java versions, forgetting `shutdown()`, so the program keeps running.

## Interview questions

1. How do `submit()` and `execute()` differ?
2. What is the risk of an unbounded queue?
3. When would you use virtual threads?
