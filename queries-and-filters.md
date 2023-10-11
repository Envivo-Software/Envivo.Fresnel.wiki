# Queries & Filters

Queries/filters are used in a number of places within a domain. To create a one, follow the steps in the [Query Specifications](query-specifications) section.

Here are a few examples of how query filters are used.

### Setting object and collection Properties

In this example, the `SaveableEntityQuerySpecification` filter restricts the possible choices when setting the `Product` property. The `FilterQuerySpecification` attribute is used to assign the filter to the property:

```csharp
/// <summary>
/// This object will open a selection dialog
/// </summary>
[Relationship(RelationshipType.Has)]
[FilterQuerySpecification(typeof(SaveableEntityQuerySpecification))]//👈
public SaveableEntity SingleEntityUsingDialog { get; set; }
```

In the UI, clicking the “**Link to another Saveable Entity here**” button opens a selection dialog, where the filtered items come from the `SaveableEntityQuerySpecification`:

![](images/query-property.png)

![](images/query-property-filter-results.png)

Selecting an item then clicking **OK** will update the property:

![](images/query-property-selection.png)

### Setting Object Parameters for a Method

The same technique can also be used for method parameters. Apply the `FilterQuerySpecificationAttribute` to the parameter in question, like so:

```csharp
/// <summary>
/// An entry within an Order
/// </summary>
public class ShoppingCartItem : IEntity
{
    ... other members here...

    /// <summary>
    /// The categories that this product is assigned to
    /// </summary>
    [Relationship(RelationshipType.Has)]
    public ICollection<Category> Categories { get; set; }

    /// <summary>
    /// Assigns the selected Categories to this Product
    /// </summary>
    /// <param name="categories"></param>
    public void AssignCategories(
        [FilterQuerySpecification(typeof(CategoryQuerySpecification))] //👈
        IEnumerable<Category> categories)
    {
        foreach (var category in categories)
        {
            this.Categories.Add(category);
        }
    }

}
```

Clicking the Method button opens a selection dialog, showing the results of the query:

![](images/queries-method-button.png)

![](images/queries-selection-dialog-mutliple.png)

Because the target property is a collection, the dialog allows multiple items to be selected.

*Copyright © 2022-2023 Envivo Software*