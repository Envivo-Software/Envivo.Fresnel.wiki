# Relationships and UI behaviour

This section relates specifically to [Object Properties](object-properties) and [Collection Properties](collection-propertiess).

The UI changes its behaviour based on the `RelationshipType` and `UiRenderOption` configurations.

## Properties without a `RelationshipType`

If you have an object (or collection property) that doesn't have a `Relationship` defined, the UI will:
- Render the property value on a separate tab
- Prevent the Add operation
- Prevent inline editing

```csharp
public AssociatedObject NoRelationshipAndInlineSimple { get; set; } = new();
```
![](images/relationships-and-ui-default-rendering.png)


## `RelationshipType.Has` + `UiRenderOption.InlineSimple`:

These properties are rendered as a single line. To see or edit the details, click the *View* button.

```csharp
[Relationship(RelationshipType.Has)] //👈
[UI(UiRenderOption.InlineSimple)] //👈
public AssociatedObject AssociatedAndInlineSimple { get; set; } = new();
```
![](images/relationships-and-ui-has-simple.png)


## `RelationshipType.Has` + `UiRenderOption.InlineExpanded`:

These properties are rendered in-line, but are **not editable**. Parent objects may **not** modify the values if they do not *own* them.

To edit the details, the value must be opened in a separate explorer.

```csharp
[Relationship(RelationshipType.Has)] //👈
[UI(UiRenderOption.InlineExpanded)] //👈
public AssociatedObject AssociatedAndInlineExpanded { get; set; } = new();
```
![](images/relationships-and-ui-has-expanded.png)


## `RelationshipType.Owns` + `UiRenderOption.InlineSimple`:

These properties are rendered as a single line. To see or edit the details, click the *View* button.

```csharp
[Relationship(RelationshipType.Owns)] //👈
[UI(UiRenderOption.InlineSimple)] //👈
public OwnedObject OwnedAndInlineSimple { get; set; } = new();
```

![](images/relationships-and-ui-owns-simple.png)

## `RelationshipType.Owns` + `UiRenderOption.InlineExpanded`:

These properties are rendered in-line, and *are* editable. Because the parent object owns the property value, any modifications are safely within the bounds of the parent object.

```csharp
[Relationship(RelationshipType.Owns)] //👈
[UI(UiRenderOption.InlineExpanded)] //👈
public OwnedObject OwnedAndInlineExpanded { get; set; } = new();
```

![](images/relationships-and-ui-owns-expanded.png)


## 💡 Developer Tips

### Robust domain models ***always*** take precedence over UI optimisations

A question that may come up during your collaboration sessions is *"Can we have in-line editing, to make the UI easier to use?"*.

The answer to this question is often "**No.**" You should carefully review the `RelationshipTypes` with your Domain Experts, to ensure they reflect the *truth* of the domain.

UI and UX concerns should be handled as a separate activity, outside of your model design sessions.

*Copyright © 2022-2023 Envivo Software*