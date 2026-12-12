---
{"title":"Java","order":17.1,"navSection":"Coming from another language"}
---

You can call Java libraries directly from Kalm. Top-level functions give you a place for behavior that would otherwise live in a utility class.

## Static methods

Put a function at the top level and use `pub` to expose it. `Text` maps to Java’s `String`.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```java Greeting.java {"pane":"Java"}
public final class Greeting {
    public static String greet(String name) {
        return "Hello, " + name;
    }
}
```
```kalm Kalm
pub fun greet(name: Text) -> Text =
    @"Hello, $name"
```
::::

## Java libraries

Replace `import` with `use`. The type and method names stay the same.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```java CalendarYear.java {"pane":"Java"}
import java.time.LocalDate;

public final class CalendarYear {
    public static int year() {
        return LocalDate.now().getYear();
    }
}
```
```kalm Kalm
use java.time.LocalDate

pub fun year() -> int =
    LocalDate.now().getYear()
```
::::

Continue with [Java interoperability](/docs/java/) or compare [another language](/docs/from-another-language/).
