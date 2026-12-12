---
{"title":"Kotlin","order":17.2,"navSection":"Coming from another language"}
---

Nullable types and expression bodies will feel familiar. Kalm’s public signatures use `Text` for strings and `->` before the result type.

## Nullable values

Keep `?.` for safe member access. Use `??` where Kotlin uses `?:`.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```kotlin Kotlin
fun length(name: String?): Int =
    name?.length ?: 0
```
```kalm Kalm
pub fun length(name: Text?) -> int =
    name?.length() ?? 0
```
::::

## Default arguments

Trailing parameters can have defaults. The caller can omit the argument in both languages.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```kotlin Kotlin
fun greet(name: String = "Guest"): String =
    "Hello, $name"
```
```kalm Kalm
pub fun greet(name: Text = "Guest") -> Text =
    @"Hello, $name"
```
::::

Continue with [Functions and flow](/docs/language/functions/) or compare [another language](/docs/from-another-language/).
