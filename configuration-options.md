# Configuration Options

All configurations are applied using `Attributes` on the relevant class or member:

```csharp
[Relationship(type: RelationshipType.Has)]
[UI(renderOption: UiRenderOption.InlineSimple)]
[FilterQuerySpecification(typeof(ProductQuerySpecification))]
public Product Product { get; set; }
```

These options are used to configure UI display and behaviour:

### Envivo.Fresnel.ModelAttributes.AllowedOperationsAttribute

```csharp
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Property | AttributeTargets.Parameter | AttributeTargets.Method)]
```

| Property | Description | Type | Default |
|----------|-------------|------|---------|
| CanCreate | Determines if user the can create instances of the class | bool | true |
| CanRead | Determines if user the can read the property | bool | true |
| CanModify | Determines if user the can edit the property | bool | true |
| CanAdd | Determines if user the can add objects to the property | bool | true |
| CanRemove | Determines if user the can remove objects from the property | true |
| CanClear | Determines if user the can clear the property | bool | true |
| CanInvoke | Determines if user the can invoke the method | bool | true |

### Envivo.Fresnel.ModelAttributes.FilterQuerySpecificationAttribute

```csharp
[AttributeUsage(AttributeTargets.Property | AttributeTargets.Parameter)]
```

| Property | Description | Type | Default |
|----------|-------------|------|---------|
| SpecificationType | The [QuerySpecification](query-specifications) used to populate a selection list for the user to select from. | Type | |

### Envivo.Fresnel.ModelAttributes.HiddenMembersAttribute

```csharp
[AttributeUsage(AttributeTargets.Class)]
```

| Property | Description | Type | Default |
|----------|-------------|------|---------|
| Names | A list of property names that should be hidden in the UI. Note that this is a global list, and applies to **all** classes/members within your model | string[] |  |

### Envivo.Fresnel.ModelAttributes.RelationshipAttribute

```csharp
[AttributeUsage(AttributeTargets.Property | AttributeTargets.Parameter)]
```

| Property | Description | Type | Default |
|----------|-------------|------|---------|
| Type | Determines whether objects can be created or added to a property (or collection). See [Object Properties](object-properties) and [Collection Properties](collection-properties) for examples. | RelationshipType | Has |

#### _RelationshipType values_

| Value | Description |
|-------|-------------|
| Has | Aka Aggregation. This object is related to the property's content(s). Deleting this object will not affect these contents. |
| Owns | Aka Composition. This object owns the properties content(s) . Deleting this object should delete the contents too. |
| OwnedBy | This object is owned by the property's content. This is only relevant for objects, not collections. |

### Envivo.Fresnel.ModelAttributes.UIAttribute

```csharp
[AttributeUsage(AttributeTargets.Property | AttributeTargets.Parameter)]
```

| Property | Description | Type | Default |
|----------|-------------|------|---------|
| RenderOption | Determines how the object property is rendered in the panel | UiRenderOption | SeparateTabExpanded |
| PreferredControl | Uses a specific HTML control to render the property or parameter | UiControlType | None |
| TrueValue | The text value to use for boolean TRUE | string | "Yes" |
| FalseValue | The text value to use for boolean FALSE | string | "No" |
| DecimalPlaces | The number of decimal places to show for decimal and float numbers | int | 3 |

#### _UiRenderOption values_

| Value | Description |
| ----- | ----------- |
| InlineSimple | The object is show as a single entry |
| InlineExpanded | The object's properties are expanded |
| SeparateTabExpanded | The object's properties are shown in a separate tab |

#### _UiControlType values_

Note: These only work if the applied property or parameter has a suitable type.

| Value |
| ----- |
| Checkbox |
| Color |
| Currency |
| Date |
| DateTimeLocal |
| Email |
| File |
| Html |
| Image |
| Month |
| Number |
| Password |
| PostalCode |
| Radio |
| Range |
| Search |
| Select |
| Switch |
| Telephone |
| Text |
| TextArea |
| Time |
| TimeDuration |
| Upload |
| Url |
| Week |

### Envivo.Fresnel.ModelAttributes.VisibilityAttribute

```csharp
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Property | AttributeTargets.Method | AttributeTargets.Parameter)]
```

| Property | Description | Type | Default |
|----------|-------------|------|---------|
IsVisible | Determines if the class or member is visible in the UI | bool | true |

*Copyright © 2022 Envivo Software*