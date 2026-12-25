---
title: "ArrayList vs LinkedList"
description: "Choosing between an array and linked nodes."
weight: 5
---
`ArrayList` uses a resizable array, so reading by index is O(1). `LinkedList` must walk its nodes, which is O(n). `ArrayList` is the usual default. For a queue or stack, consider `ArrayDeque`.

```java
List<Integer> nums = new ArrayList<>(List.of(10, 20, 30));
nums.remove(1);                  // removes index 1
nums.remove(Integer.valueOf(30)); // removes the value 30
System.out.println(nums);        // [10]
```

## Common mistake

Looping over a `LinkedList` with `get(i)`, which takes O(n²) in total.

## Interview questions

1. Why can inserting in a `LinkedList` still be O(n)?
2. How does an `ArrayList` grow?
3. Which uses more memory per element?
