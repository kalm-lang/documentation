---
{"title":"Python","order":17.3,"navSection":"Coming from another language"}
---

Keep the indentation you’re used to. Add types at function boundaries, or use a `.kalms` script for a small standalone task.

## Run a script from top to bottom

Save the Kalm version as `greet.kalms` and run `kalm shell -f greet.kalms`. Top-level statements run in order.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```python Python {"pane":"Python"}
names = ["Mira", "Ari"]
for name in names:
    print(f"Hello, {name}!")
```
```kalms greet.kalms {"pane":"Kalm Script"}
fix names: List<Text> = ["Mira", "Ari"]
for name in names:
    sayLine(@"Hello, $name!")
```
::::

## Count items that meet a condition

The loop and indentation stay familiar. The function takes `List<Int>`, and `var` lets you update the counter.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```python Python {"pane":"Python"}
def count_positive(values: list[int]) -> int:
    count = 0
    for value in values:
        if value > 0:
            count += 1
    return count
```
```kalm Example.kalm {"pane":"Kalm"}
pub fun countPositive(values: List<Int>) -> int:
    var count = 0
    for value in values:
        if value > 0:
            count += 1
    return count
```
::::

## Write a small test

Kalm uses a named `test` block and an `expect` assertion. Put project tests under `src/test/kalm` and run `kalm test`.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```python Python {"pane":"Python"}
def shipping(subtotal: int) -> int:
    return 0 if subtotal >= 50 else 5

def test_free_shipping_threshold():
    assert shipping(49) == 5
    assert shipping(50) == 0
```
```kalm ShippingTest.kalm {"pane":"Kalm"}
fun shipping(subtotal: int) -> int =
    subtotal >= 50 ? 0 : 5

test "free shipping starts at 50":
    expect shipping(49) == 5
    expect shipping(50) == 0
```
::::

Continue with the [learning path](/learn/path/) or compare [another language](/docs/from-another-language/).
