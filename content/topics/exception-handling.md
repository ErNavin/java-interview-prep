---
title: "Exception handling"
description: "Checked, unchecked and try-with-resources."
weight: 6
---
Checked exceptions must be caught or declared. Subclasses of `RuntimeException` and `Error` are unchecked. Try-with-resources closes resources automatically.

```java
try (var reader = new BufferedReader(new StringReader("42x"))) {
    int n = Integer.parseInt(reader.readLine());
    System.out.println(n);
} catch (NumberFormatException e) {
    System.out.println("Not a number");
} catch (IOException e) {
    throw new UncheckedIOException(e);
}
```

## Common mistake

Catching `Exception` and doing nothing, which hides the failure.

## Interview questions

1. What is the difference between `throw` and `throws`?
2. In what order are resources closed?
3. What happens if `finally` returns a value?
