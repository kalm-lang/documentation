---
{"title":"C#","order":17.5,"navSection":"Coming from another language"}
---

Kalm shares familiar null and data patterns with C#. Its runtime and library ecosystem are on the JVM.

## Immutable data

A Kalm `data` declaration describes named components and compiles to a Java record.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```csharp C#
public record Point(int X, int Y);
```
```kalm Kalm
pub data Point(x: int, y: int)
```
::::

## Nullable references

The `?` marks a type that can hold null. As in C#, `??` supplies the fallback.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```csharp C#
static string Label(string? name) =>
    name ?? "Guest";
```
```kalm Kalm
pub fun label(name: Text?) -> Text =
    name ?? "Guest"
```
::::

Continue with [Types and contracts](/docs/language/types/) or compare [another language](/docs/from-another-language/).
