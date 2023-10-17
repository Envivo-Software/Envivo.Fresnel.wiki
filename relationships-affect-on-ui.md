# Relationships and UI behaviour

This section relates specifically to [Object Properties](object-properties) and [Collection Properties](collection-propertiess).

The UI changes its behaviour based on the `RelationshipType` and `UiRenderOption` configurations.

## Properties without a `RelationshipType`

If you have an object (or collection property) that doesn't have a `Relationship` defined, the UI will:
- Render the property value on a separate tab
- Prevent certain operations

```csharp
public Product Product { get; set; }
```

## `RelationshipType.Has` + `UiRenderOption.InlineSimple`

These properties are rendered as a single line. To see or edit the details, click the *View* button.

```csharp
[Relationship(RelationshipType.Has)] //👈
[UI(UiRenderOption.InlineSimple)] //👈
public Product Product { get; set; }
```


## `RelationshipType.Has` + `UiRenderOption.InlineExpanded`

These properties are rendered in-line, but are **not editable**. Parent objects may **not** modify the values if they do not *own* them.

To edit the details, the value must be opened in a separate explorer.

```csharp
[Relationship(RelationshipType.Has)] //👈
[UI(UiRenderOption.InlineExpanded)] //👈
public Product Product { get; set; }
```


## `RelationshipType.Owns` + `UiRenderOption.InlineSimple`

These properties are rendered as a single line. To see or edit the details, click the *View* button.

```csharp
[Relationship(RelationshipType.Owns)] //👈
[UI(UiRenderOption.InlineExpanded)] //👈
public Product Product { get; set; }
```


## `RelationshipType.Owns` + `UiRenderOption.InlineExpanded`

These properties are rendered in-line, and *are* editable. Because the parent object owns the property value, any modifications are safely within the bounds of the parent object.

```csharp
[Relationship(RelationshipType.Owns)] //👈
[UI(UiRenderOption.InlineExpanded)] //👈
public Product Product { get; set; }
```

## 💡 Developer Tips
This question may come up often during your collaboration sessions:

*"Can we have in-line editing, to make the UI easier to use?"*.

At that point: **STOP!!** 

Carefully consider the `RelationshipTypes`, and ensure they reflect the *truth* of the domain. Robust domain models ***always*** take precedence over UI optimisations.

*Copyright © 2022-2023 Envivo Software*