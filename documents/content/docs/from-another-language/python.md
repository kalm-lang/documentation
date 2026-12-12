---
{"title":"Python","order":17.3,"navSection":"Coming from another language"}
---

Kalm can use indentation for blocks. Function signatures declare the types the JVM code will use.

## Functions and blocks

The colon still starts an indented body. Write `fun` and give each parameter a type.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```python Python
def absolute(value: int) -> int:
    if value < 0:
        return -value
    return value
```
```kalm Kalm
pub fun absolute(value: int) -> int:
    if value < 0:
        return -value
    return value
```
::::

## Missing values

Kalm spells `None` as `null`. Use `Text?` when a string may be absent and `??` to supply a fallback.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```python Python
def label(name: str | None) -> str:
    return "Guest" if name is None else name
```
```kalm Kalm
pub fun label(name: Text?) -> Text =
    name ?? "Guest"
```
::::

Continue with [Values and nullability](/docs/language/values/) or compare [another language](/docs/from-another-language/).
