---
title: "synchronized, volatile and atomics"
description: "Visibility and atomicity between threads."
weight: 7
---
`volatile` makes writes visible to other threads but does not make `count++` atomic. `synchronized` gives mutual exclusion and visibility. Atomic classes update one value safely without an explicit lock.

```java
AtomicInteger count = new AtomicInteger();
Runnable task = () -> {
    for (int i = 0; i < 1000; i++) count.incrementAndGet();
};
Thread a = new Thread(task);
Thread b = new Thread(task);
a.start(); b.start();
a.join(); b.join(); // the method must handle InterruptedException
System.out.println(count.get()); // 2000
```

## Common mistake

Using a `volatile int` as a shared counter.

## Interview questions

1. What is a happens-before relationship?
2. What is compare-and-swap?
3. What causes a deadlock?
