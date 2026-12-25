---
title: "Designing an immutable class"
description: "Objects whose state cannot change after creation."
weight: 10
---
Make the class final or use a record, keep fields private and final, offer no setters, and copy mutable inputs.

```java
record Team(String name, List<String> members) {
    Team {
        members = List.copyOf(members);
    }
}

List<String> names = new ArrayList<>(List.of("Asha"));
Team team = new Team("Core", names);
names.add("Ben");

System.out.println(team.members()); // [Asha]
```

## Common mistake

Assuming `final` makes a list unchangeable. It only stops the field from pointing to another list.

## Interview questions

1. Why are immutable objects thread-safe?
2. What is a defensive copy?
3. Does `List.copyOf()` copy the elements themselves?
