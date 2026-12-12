---
{"title":"TypeScript","order":17.4,"navSection":"Coming from another language"}
---

Kalm keeps familiar type annotations and null checks, and compiles to JVM classes.

## Bindings

Use `fix` for a binding that cannot be reassigned, `var` for one that can.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```typescript TypeScript
const step = 2;
let total = 0;
total += step;
```
```kalm Kalm
pub fun total() -> int {
    fix step = 2
    var total = 0
    total += step
    return total
}
```
::::

## Nullable values

Use `Text?` for a string or `null`. Kalm uses `null` to represent absence, and `??` supplies a fallback.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```typescript TypeScript
function label(name: string | null): string {
    return name ?? "Guest";
}
```
```kalm Kalm
pub fun label(name: Text?) -> Text =
    name ?? "Guest"
```
::::

Continue with [Values and nullability](/docs/language/values/) or compare [another language](/docs/from-another-language/).
