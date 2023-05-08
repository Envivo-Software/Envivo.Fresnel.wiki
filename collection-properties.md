# Collection Properties

Collection properties are similar to Object properties:

```csharp
public class ShoppingCart : IAggregateRoot
{
    private ICollection<ShoppingCartItem> _Items = new List<ShoppingCartItem>();

    /// <summary>
    /// <inheritdoc/>
    /// </summary>
    [Key]
    public Guid Id { get; set; }

    /// <summary>
    /// The items contained within this cart
    /// </summary>
    [Relationship(RelationshipType.Owns)]
    [UI(isShownInline: true)]
    public ICollection<ShoppingCartItem> Items
    {
        get { return _Items; }
        set { _Items = value; }
    }

    ...
}
```

![](images/image-59-1024x319.png)

## Relationships

Like objects, collections of objects may have the following relationship types:

| Relationship | Description |
| --- | ----------- |
| **Has** *(aka "Aggregation")* | Object B is linked to Collection A.<br>Object B will always exist, regardless of what happens to Collection A. |
| **Owns** *(aka "Composition")* | Object B is part of Collection A.<br>If Collection A is destroyed, Object B will cease to exist. |

These relationships are declared using the `Relationship` attribute, like so:

```csharp
    [Relationship(RelationshipType.Owns)]
    public ICollection<OrderItem> OrderItems
    {
        get { return _OrderItems; }
        set { _OrderItems = value; }
    }
```

### “Has” relationship

With this relationship, you can only add **_existing_** objects to the collection via the **Add existing** option:

![](images/image-62-1024x374.png)

As with object properties, the UI only allow selections from an existing set of objects, so you need to declare the query that will provide that set. See [Queries and Filters](queries-and-filters) for more information.

### “Owns” relationship

With this relationship, you can only add **_new_** objects to the collection via the **Add new** option:

![](images/image-63-1024x374.png)

## Custom association logic

There may be times when extra domain logic needs to run whenever an object is added to a collection.  
For example, object B may need a reference back to it's parent A.  
Similarly, you may want custom logic whenever an object is _removed_ from a collection.

You can use one of these strategies to achieve this:

### 1\. Custom collections

Create a custom collection that embeds the domain logic within the appropriate methods:

```csharp
public class ShoppingCartItems: IList<ShoppingCartItem>
{
    private ICollection<ShoppingCartItem> _Items = new List<ShoppingCartItem>();

    [Relationship(RelationshipType.OwnedBy)]
    public ShoppingCart ShoppingCart { get; internal set; }

    public void Add(ShoppingCartItem itemToAdd)
    {
        _OrderItems.Add(itemToAdd);
        itemToAdd.ShoppingCart = this.ShoppingCart;   // Custom logic to run on Add
    }

    public void Remove(ShoppingCartItem itemToAdd)
    {
        _OrderItems.Remove(itemToAdd);
        itemToAdd.ShoppingCart = null;                // Custom logic to run on Remove
    }

    // other members here
}
```

And use the custom collection type within your object:

```csharp
public class ShoppingCart: IAggregateRoot
{
    private ShoppingCartItems _ShoppingCartItems = new ShoppingCartItems();

    [Relationship(RelationshipType.Owns)]
    public ShoppingCartItems Items 
    { 
         get => _ShoppingCartItems; 
         set => _ShoppingCartItems = value;
    }
}
```

### 2\. Specially named Add and Remove methods

Alongside the collection property, write new `AddTo\[PropertyName\]` and `RemoveFrom \[PropertyName\]*` methods that accept the object:

```csharp
public class ShoppingCart : IAggregateRoot
{
    private ShoppingCartItems _Items = new ShoppingCartItems();

    [Relationship(RelationshipType.Owns)]
    public ICollection<ShoppingCartItem> Items
    { 
         get => _Items; 
         set => _Items = value;
    }

    public void AddToItems(ShoppingCartItem itemToAdd)
    {
        _Items.Add(itemToAdd);
        itemToAdd.ShoppingCart = this;            // Custom logic to run on Add
    }

    public void RemoveFromItems(ShoppingCartItem itemToRemove)
    {
        _Items.Remove(itemToRemove);
        itemToRemove.ShoppingCart = null;         // Custom logic to run on Remove
    }
}
```

At run-time, Fresnel will use these specially named methods to add or remove collection elements.

Both options have their pros and cons, so use the one that best fits your model.

## Guidelines

- Prefer interface types (`ICollection<T>`, `IList<T>`) over concrete types (e.g. `List<T>`)
- Initialise the collection immediately, to prevent null exceptions
- When adding references to **Aggregate Roots**, you may need intermediary **Aggregate References**.  See the [AggregateReference](aggregate-references) section for more information.

*Copyright © 2022-2023 Envivo Software*