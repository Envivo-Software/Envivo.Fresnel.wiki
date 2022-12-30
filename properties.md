# Properties

Properties are rendered using a widget appropriate to the property's type. So a class like this:

```csharp
    public class PropertyTypes
    {
        public Guid Id { get; set; }

        public bool A_Boolean { get; set; }

        public char A_Char { get; set; }

        public string A_String { get; set; }

        public int An_Int { get; set; }

        public double A_Double { get; set; }

        public float A_Float { get; set; }

        public DateTime A_DateTime { get; set; }
    }
```

Will appear in the UI like this:

![](images/image-21-1024x394.png)

### Scope

All properties following standard .NET scoping rules:

- Properties with public Getters are visible in the UI
- Properties with public Setters are editable in the UI
- Internal and private properties are not visible

For example, these properties:

```csharp
    public string EditableValue { get; set; }

    public string ReadOnlyValue { get; internal set; }

    internal string HiddenValue { get; set; }
```

Would appear like so:

![](images/image-22-1024x203.png)

## Code comments = Ubiquitous Language

Code comments play a vital role in your domain model. When you add comments to your properties, the UI will display them:

![](images/image-57-1024x260.png)

Code comments should reflect the _ubiquitous language_ ([see definition here](https://martinfowler.com/bliki/UbiquitousLanguage.html)), which in turn improves the dialogue with your domain experts.

## Nullable properties

Nullable properties show an additional button to clear the value:

![](images/image-28-1024x303.png)

*Copyright © 2022-2023 Envivo Software*