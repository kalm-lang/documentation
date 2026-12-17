---
{"title":"TypeScript","order":17.4,"navSection":"Coming from another language"}
---

Bring your habits around narrowing and immutable bindings. The biggest difference here is how a type satisfies an interface.

## Narrow a value before calling a method

For a stable binding, `is Text` narrows its type inside the true branch, much like a `typeof` check.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```typescript TypeScript {"pane":"TypeScript"}
function caption(value: unknown): string {
    if (typeof value === "string") {
        return value.toUpperCase();
    }
    return "(unknown)";
}
```
```kalm Example.kalm {"pane":"Kalm"}
pub fun caption(value: Any?) -> Text {
    if value is Text {
        return value.upper()
    }
    return "(unknown)"
}
```
::::

## Declare the contract explicitly

TypeScript accepts a matching object shape. Kalm requires the type to declare `implements`; matching method names alone don’t satisfy the contract.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```typescript TypeScript {"pane":"TypeScript"}
interface Clock {
    now(): string;
}

const clock: Clock = {
    now: () => "09:00"
};
```
```kalm Example.kalm {"pane":"Kalm"}
contract Clock {
    fun now() -> Text
}

class FixedClock implements Clock {
    override fun now() -> Text = "09:00"
}
```
::::

## Separate rebinding from updating

Use `fix` where the variable should stay bound to the same value and `var` for a counter you update.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```typescript TypeScript {"pane":"TypeScript"}
function total(): number {
    const step = 2;
    let count = 0;
    count += step;
    return count;
}
```
```kalm Example.kalm {"pane":"Kalm"}
pub fun total() -> int {
    fix step = 2
    var count = 0
    count += step
    return count
}
```
::::

Continue with [Types and contracts](/docs/language/types/) or compare [another language](/docs/from-another-language/).
