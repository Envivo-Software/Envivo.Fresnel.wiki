# Queries & Filters

Queries/filters are used in a number of places within a domain. To create a one, follow the steps in [Query Specifications](query-specifications) section.

Here are a few examples of how query filters are used.

### Setting object and collection Properties

In this example, the **ProductQuerySpecification** filter is used when setting the **Product** property. The **FilterQuerySpecification** attribute is used to declare the filter:

```csharp
/// <summary>
/// An entry within an Order
/// </summary>
public class ShoppingCartItem : IEntity
{
    ///... other members here...

    /// <summary>
    /// The Product added to the cart
    /// </summary>
    [Relationship(type: RelationshipType.Has)]
    [FilterQuerySpecification(typeof(ProductQuerySpecification))]
    public Product Product { get; set; }

    ///... other members here...
}
```

In the UI, clicking the “**Link to another Product here**” button opens a selection dialog, where the items are the results of the Query Specification:

![](images/image-72-1024x295.png)

![](images/image-74.png)

Selecting an item then clicking **OK** will update the property:

![](images/image-75-1024x458.png)

### Setting Object Parameters for a Method

The same technique can also be used for method parameters. Apply the ****FilterQuerySpecificationAttribute**** to the parameter in question, like so:

```csharp
/// <summary>
/// An entry within an Order
/// </summary>
public class ShoppingCartItem : IEntity
{
    /// ... other members here...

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
        [FilterQuerySpecification(typeof(CategoryQuerySpecification))]
        IEnumerable<Category> categories)
    {
        foreach (var category in categories)
        {
            this.Categories.Add(category);
        }
    }

}
```

Clicking the button in the UI opens a selection dialog, showing the results of the query:

![](images/image-80-1024x342.png)

![](images/image-81.png)

Because the target property is a collection, the dialog allows multiple items to be selected.

*Copyright © 2022 Envivo Software*