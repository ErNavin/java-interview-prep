---
title: "equals() and hashCode()"
description: "The contract that hash-based collections rely on."
weight: 4
---
Objects that are equal must return the same hash code. A record generates both methods from its components.

```java
record Employee(int id, String name) {}

Set<Employee> team = new HashSet<>();
team.add(new Employee(1, "Asha"));
team.add(new Employee(1, "Asha"));

System.out.println(team.size()); // 1
```

## Common mistake

Overriding `equals()` without `hashCode()`, so a `HashSet` can keep duplicates.

## Interview questions

1. Can two unequal objects share a hash code?
2. What properties must `equals()` have?
3. Why should fields used in `hashCode()` stay unchanged?
