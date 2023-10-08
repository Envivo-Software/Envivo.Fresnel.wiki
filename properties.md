# Properties

Properties are rendered using a widget appropriate to the property's type. So a class like this:

```csharp
    public class MultiType
    {
        public Guid Id { get; set; }

        public bool A_Boolean { get; set; }

        public string A_String { get; set; }

        public int An_Int { get; set; }

        public double A_Double { get; set; }

        public float A_Float { get; set; }

        public DateTime A_DateTime { get; set; }
    }
```

Will appear like this in the UI:

![](images/properties-multi-type.png)

### Scope

All properties following standard .NET scoping rules:

- Properties with public Getters are visible in the UI
- Properties with public Setters are editable in the UI
- Internal and private properties are not visible

For example, these properties:

```csharp
    public string PublicGetterAndPublicSetter { get; set; }

    public string PublicGetterAndHiddenSetter { get; internal set; }

    internal string InternalGetterAndInternalSetter { get; set; }

```

Would appear like so:

![](images/properties-scopes.png)

## Code comments = Ubiquitous Language

Code comments play a vital role in your domain model. When you add comments to your properties, the UI will display them:

![](images/properties-comments.png)

Code comments should reflect the _ubiquitous language_ ([see definition here](https://martinfowler.com/bliki/UbiquitousLanguage.html)), which in turn improves the dialogue with your domain experts.

## Nullable properties

Nullable properties show an additional button to clear the value:

![](images/properties-nullable.png)

*Copyright © 2022-2023 Envivo Software*