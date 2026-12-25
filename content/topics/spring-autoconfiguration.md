---
title: "Spring Boot auto-configuration"
description: "How Boot creates beans from what it finds."
weight: 9
---
Spring Boot configures beans based on the classpath, properties and existing beans. Conditions decide what applies, and your own bean can make a default back off.

```java
@AutoConfiguration
public class GreetingAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    Clock appClock() {
        return Clock.systemUTC();
    }
}
```

## Common mistake

Expecting component scanning to find auto-configuration in a library. List the class in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`.

## Interview questions

1. What does `@SpringBootApplication` combine?
2. How do you exclude an auto-configuration?
3. How can you see which conditions matched?
