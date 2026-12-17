---
{"title":"C#","order":17.5,"navSection":"Coming from another language"}
---

Start with the C# features you use to model an API: properties, records, and extension methods.

## Give a property custom accessors

Kalm splits the getter and setter into `read` and `write`. They compile to conventional Java accessor methods.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```csharp C# {"pane":"C#"}
public class Profile {
    private string name = "Guest";

    public string DisplayName {
        get => name;
        set => name = value;
    }
}
```
```kalm Profile.kalm {"pane":"Kalm"}
pub class Profile {
    private var name: Text = "Guest"

    read displayName: Text = name
    write displayName(value: Text) {
        name = value
    }
}
```
::::

## Model a value as a record

Kalm’s `data` produces a Java record. Read a component with an accessor such as `point.x()`.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```csharp C# {"pane":"C#"}
public record Point(int X, int Y);
```
```kalm Point.kalm {"pane":"Kalm"}
pub data Point(x: int, y: int)
```
::::

## Add a method to an existing type

An `augment` groups extension functions by receiver type. Use `self` for the receiver where C# uses a `this` parameter.

::::compare {"presentation":"showcase","locks":{"dialect":true}}
```csharp C# {"pane":"C#"}
public static class Labels {
    public static string Bracketed(this string text) =>
        "[" + text + "]";
}
```
```kalm Example.kalm {"pane":"Kalm"}
augment Text {
    fun bracketed() -> Text = "[" + self + "]"
}

pub fun label() -> Text = "ready".bracketed()
```
::::

Continue with [Properties and tests](/docs/language/properties/) or compare [another language](/docs/from-another-language/).
