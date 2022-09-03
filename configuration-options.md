# Configuration Options

All configurations are applied using **Attributes** on the relevant class or member:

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

<table><tbody><tr><td><strong>Property</strong></td><td><strong>Description</strong></td><td><strong>Type</strong></td><td><strong>Default</strong></td></tr><tr><td>CanCreate</td><td>Determines if user the can create instances of the class</td><td>bool</td><td>true</td></tr><tr><td>CanRead</td><td>Determines if user the can read the property</td><td>bool</td><td>true</td></tr><tr><td>CanModify</td><td>Determines if user the can edit the property</td><td>bool</td><td>true</td></tr><tr><td>CanAdd</td><td>Determines if user the can add objects to the property</td><td>bool</td><td>true</td></tr><tr><td>CanRemove</td><td>Determines if user the can remove objects from the property</td><td>bool</td><td>true</td></tr><tr><td>CanClear</td><td>Determines if user the can clear the property</td><td>bool</td><td>true</td></tr><tr><td>CanInvoke</td><td>Determines if user the can invoke the method</td><td>bool</td><td>true</td></tr></tbody></table>

### Envivo.Fresnel.ModelAttributes.FilterQuerySpecificationAttribute

```csharp
[AttributeUsage(AttributeTargets.Property | AttributeTargets.Parameter)]
```

<table><tbody><tr><td><strong>Property</strong></td><td><strong>Description</strong></td><td><strong>Type</strong></td><td><strong>Default</strong></td></tr><tr><td>SpecificationType</td><td>The <a href="./query-specifications/" data-type="docs" data-id="1058">QuerySpecification </a>used to populate a selection list for the user to select from.</td><td>Type</td><td></td></tr></tbody></table>

### Envivo.Fresnel.ModelAttributes.HiddenMembersAttribute

```csharp
[AttributeUsage(AttributeTargets.Class)]
```

<table><tbody><tr><td><strong>Property</strong></td><td><strong>Description</strong></td><td><strong>Type</strong></td><td><strong>Default</strong></td></tr><tr><td>Names</td><td>A list of property names that should be hidden in the UI. Note that this is a global list, and applies to <em>all </em>classes/members within your model</td><td>string[]</td><td></td></tr></tbody></table>

### Envivo.Fresnel.ModelAttributes.RelationshipAttribute

```csharp
[AttributeUsage(AttributeTargets.Property | AttributeTargets.Parameter)]
```

<table><tbody><tr><td><strong>Property</strong></td><td><strong>Description</strong></td><td><strong>Type</strong></td><td><strong>Default</strong></td></tr><tr><td>Type</td><td>Determines whether objects can be created or added to a property (or collection). See <a href="./object-properties/" data-type="docs" data-id="645">Object Properties</a> and <a href="./collection-properties/" data-type="docs" data-id="647">Collection Properties</a> for examples.</td><td>RelationshipType</td><td>Has</td></tr></tbody></table>

#### _RelationshipType values_

<table><tbody><tr><td><strong>Value</strong></td><td><strong>Description</strong></td></tr><tr><td>Has</td><td>Aka Aggregation. This object is related to the property's content(s). Deleting this object will not affect these contents.</td></tr><tr><td>Owns</td><td>Aka Composition. This object owns the properties content(s) . Deleting this object should delete the contents too.</td></tr><tr><td>OwnedBy</td><td>This object is owned by the property's content. This is only relevant for objects, not collections.</td></tr></tbody></table>

### Envivo.Fresnel.ModelAttributes.UIAttribute

```csharp
[AttributeUsage(AttributeTargets.Property | AttributeTargets.Parameter)]
```

<table><tbody><tr><td><strong>Property</strong></td><td><strong>Description</strong></td><td><strong>Type</strong></td><td><strong>Default</strong></td></tr><tr><td>RenderOption</td><td>Determines how the object property is rendered in the panel</td><td>UiRenderOption</td><td>SeparateTabExpanded</td></tr><tr><td>PreferredControl</td><td>Uses a specific HTML control to render the property or parameter</td><td>UiControlType</td><td>None</td></tr><tr><td>TrueValue</td><td>The text value to use for boolean TRUE</td><td>string</td><td>"Yes"</td></tr><tr><td>FalseValue</td><td>The text value to use for boolean FALSE</td><td>string</td><td>"No"</td></tr><tr><td>DecimalPlaces</td><td>The number of decimal places to show for decimal and float numbers</td><td>int</td><td>3</td></tr></tbody></table>

#### _UiRenderOption values_

<table><tbody><tr><td><strong>Value</strong></td><td><strong>Description</strong></td></tr><tr><td>InlineSimple</td><td>The object is show as a single entry</td></tr><tr><td>InlineExpanded</td><td>The object's properties are expanded</td></tr><tr><td>SeparateTabExpanded</td><td>The object's properties are shown in a separate tab</td></tr></tbody></table>

#### _UiControlType values_

Note: These only work if the applied property or parameter has a suitable type.

<table><tbody><tr><td><strong>Value</strong></td><td></td></tr><tr><td>Checkbox<br>Color<br>Currency<br>Date<br>DateTimeLocal<br>Email<br>File<br>Html<br>Image<br>Month<br>Number<br>Password<br>PostalCode<br>Radio<br>Range<br>Search<br>Select<br>Switch<br>Telephone<br>Text<br>TextArea<br>Time<br>TimeDuration<br>Upload<br>Url<br>Week</td><td></td></tr></tbody></table>

### Envivo.Fresnel.ModelAttributes.VisibilityAttribute

```csharp
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Property | AttributeTargets.Method | AttributeTargets.Parameter)]
```

<table><tbody><tr><td><strong>Property</strong></td><td><strong>Description</strong></td><td><strong>Type</strong></td><td><strong>Default</strong></td></tr><tr><td>IsVisible</td><td>Determines if the class or member is visible in the UI</td><td>bool</td><td>true</td></tr></tbody></table>

*Copyright © 2022 Envivo Software*