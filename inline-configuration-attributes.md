# Inline Configuration Attributes

The quickest way to apply configurations is through the use of `Attributes`. Attributes can be applied to classes, interfaces, properties, methods, and method parameters, depending on their usage. If your model is constantly being updated and refactored, considering using this technique.

Here are a few examples of attributes being used:

## On classes:
```csharp

[AllowedOperations(canCreate = true)] //👈
public class MyEntity
{
}

```

## On Properties:
```csharp
[UI(preferredControl = UiControlType.TextArea)] //👈
public string Comments { get; set; }
```

## On Methods:
```csharp
[Visible(false)]
public void ExecuteAction()
{
    ...
}
```

## On Method Parameters:
```csharp
public void ExecuteAction(
    [Required] DateTime? actionedAt //👈
)
{
    ...
}
```

You can find more details in the [Configuration Options](configuration-options) section.

*Copyright © 2022-2023 Envivo Software*