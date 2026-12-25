---
title: "Java String pool"
description: "How Java reuses string literals."
weight: 3
---
Identical string literals share one object in the string pool. `new String()` always creates a separate object, and `intern()` returns the pooled one.

```java
String a = "java";
String b = "java";
String c = new String("java");

System.out.println(a == b);          // true
System.out.println(a == c);          // false
System.out.println(a == c.intern()); // true
System.out.println(a.equals(c));     // true
```

## Common mistake

Comparing string values with `==`, which checks references. Use `equals()`.

## Interview questions

1. What does `intern()` do?
2. Why are strings immutable?
3. How many objects can `new String("java")` involve?
