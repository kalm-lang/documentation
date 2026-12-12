---
{"title":"Java","order":17.1,"navSection":"Coming from another language"}
---

Reuse the Java APIs you already know. These examples show what changes at the call site, at a resource boundary, and when you expose Kalm code to Java.

## Call an existing Java API

`use` brings `LocalDate` into scope. The Java class and its methods are the same in both examples.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```java CalendarYear.java {"pane":"Java"}
import java.time.LocalDate;

class CalendarYear {
    static int year() {
        return LocalDate.now().getYear();
    }
}
```
```kalm Example.kalm {"pane":"Kalm"}
use java.time.LocalDate

pub fun year() -> int =
    LocalDate.now().getYear()
```
::::

## Close a resource automatically

Kalm’s `with` closes an `AutoCloseable` when the block exits, like Java’s try-with-resources.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```java FirstNumber.java {"pane":"Java"}
import java.util.Scanner;

class FirstNumber {
    static int firstNumber() {
        try (var input = new Scanner("42 17")) {
            return input.nextInt();
        }
    }
}
```
```kalm Example.kalm {"pane":"Kalm"}
use java.util.Scanner

pub fun firstNumber() -> int {
    with input = Scanner("42 17") {
        return input.nextInt()
    }
}
```
::::

## Expose an interface

A Kalm `contract` becomes a JVM interface. Java callers can use `Formatter.format` as they would with the Java declaration.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```java Formatter.java {"pane":"Java"}
public interface Formatter {
    String format(String value);
}
```
```kalm Formatter.kalm {"pane":"Kalm"}
pub contract Formatter {
    fun format(value: Text) -> Text
}
```
::::

Continue with [Java interoperability](/docs/java/) or compare [another language](/docs/from-another-language/).
