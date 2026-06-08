# Objects and Persistence

By default, all objects are _transient_ – they only exist in memory. To allow instances to be saved to a persistent data store, you'll need the two following items:

1) Add the `System.ComponentModel.DataAnnotations.KeyAttribute` to the `Id` property:

```csharp
...
using System.ComponentModel.DataAnnotations;

namespace Acme.OnlineShopping.Stock
{
    /// <summary>
    /// A Product that is sold on the web site
    /// </summary>
    public class Product
    {
        /// <summary>
        /// <inheritdoc/>
        /// </summary>
        [Key] //👈
        public Guid Id { get; init; }

    ...
}
```

NB: If you implement the `IEntity` interface, you don't need to apply the `[Key]` attribute, as it is already configured.

2) Add a [Repository](repositories) for the entity/aggregate:
  
```csharp
/// <summary>
/// Repository for managing Products in a data store
/// </summary>
public class ProductRepository : IRepository<Product> //👈
{
    // Replace this with your persistent store:
    private static readonly InMemoryRepository<Product> _InMemoryRepository = new();

	public Task<QueryResult<Product>> GetResultsAsync(QueryFilter<Product> filter, CancellationToken cancellationToken)
	{
        return _InMemoryRepository.GetResultsAsync(filter, cancellationToken);
    }
	
    public Task<Product> LoadAsync(Guid id)
    {
        return _InMemoryRepository.LoadAsync(id);
    }

    public Task<int> SaveAsync(Product aggregateRoot, IEnumerable<object> newObjects, IEnumerable<object> modifiedObjects, IEnumerable<object> deletedObjects)
    {
        return _InMemoryRepository.SaveAsync(aggregateRoot, newObjects, modifiedObjects, deletedObjects);
    }

    public Task DeleteAsync(Product aggregateRoot)
    {
        return _InMemoryRepository.DeleteAsync(aggregateRoot);
    }
}
```

These steps enable the Save option within the UI:

![](images/persistence-save-button.png)

There's not much point in saving objects if they can't be retrieved again. All persistable objects therefore have a **Search** option in the main navigation menu.

![](images/persistence-search-option.png)

This opens a simple search dialog where you can find and explore previously saved objects.

## 💡 Developer Tips
Use the `InMemoryRepository` while your model evolves. That way your model can change freely without worrying about schema changes and data migrations.

If you need to persist to the filesystem, consider using a simple document database like [LiteDB](https://www.litedb.org/).