---
{"title":"Kotlin","order":17.2,"navSection":"Coming from another language"}
---

Kalm has counterparts for several Kotlin patterns, from default arguments to forwarding an interface.

## Provide a default argument

Leaving out `prefix` uses its default. The Kalm function can also be called from Java through a generated overload.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```kotlin Kotlin {"pane":"Kotlin"}
fun label(id: Int, prefix: String = "Item"): String =
    "$prefix $id"
```
```kalm Example.kalm {"pane":"Kalm"}
pub fun label(id: int, prefix: Text = "Item") -> Text =
    @"$prefix $id"
```
::::

## Return a value from a branch

Kalm’s `match` is an expression like `when`. Use `case _` for the fallback.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```kotlin Kotlin {"pane":"Kotlin"}
fun size(count: Int): String = when (count) {
    0 -> "empty"
    1 -> "single"
    else -> "multiple"
}
```
```kalm Example.kalm {"pane":"Kalm"}
pub fun size(count: int) -> Text = match count {
    case 0 => "empty"
    case 1 => "single"
    case _ => "multiple"
}
```
::::

## Delegate an interface

Kotlin puts `by` in the class header. Kalm uses `forward` in the body to send calls to a field.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```kotlin Kotlin {"pane":"Kotlin"}
interface Sink {
    fun send(message: String)
}

class Relay(private val target: Sink) : Sink by target
```
```kalm Example.kalm {"pane":"Kalm"}
contract Sink {
    fun send(message: Text)
}

class Relay implements Sink {
    private fix target: Sink

    init(target: Sink) {
        self.target = target
    }

    forward Sink to target
}
```
::::

Continue with [Functions and flow](/docs/language/functions/) or compare [another language](/docs/from-another-language/).
