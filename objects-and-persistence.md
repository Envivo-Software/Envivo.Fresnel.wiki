# Objects and Persistence

By default, all objects are _transient_ – they only exist in memory. To allow instances to be saved to a [data store](using-a-data-store), you'll need the two following items:

1) Add the `System.ComponentModel.DataAnnotations.KeyAttribute` to the `Id` property:

```csharp
...
using System.ComponentModel.DataAnnotations;

namespace AcmeLtd.AcmeCustomerAccounts
{
    /// <summary>
    /// A record of a payment for an Order
    /// </summary>
    public class Payment : IEntity
    {
        /// <summary>
        /// <inheritdoc/>
        /// </summary>
        [Key]
        public Guid Id { get; set; }

    ...
}
```

2) Add a [Repository](repositories) for the entity/aggregate:
  
  ```csharp
  public class ProductRepository : IRepository<Product>
  {
      private static readonly InMemoryRepository<Product> _InMemoryRepository = new InMemoryRepository<Product>(BuildProductsForDemo());
  
      private static List<Product> BuildProductsForDemo()
      {
          ...
      }
  
      public IQueryable<Product> GetAll()
      {
          return _InMemoryRepository.GetAll();
      }
  
      public Product? Load(Guid id)
      {
          return _InMemoryRepository.Load(id);
      }
  
      public int Save(Product product, IEnumerable<object> newObjects, IEnumerable<object> modifiedObjects, IEnumerable<object> deletedObjects)
      {
          return _InMemoryRepository.Save(product, newObjects, modifiedObjects, deletedObjects);
      }
  
      public void Delete(Product product)
      {
          _InMemoryRepository.Delete(product);
      }
  
      public IAggregateLock? Lock(Product product)
      {
          return _InMemoryRepository.Lock(product);
      }
  
      public void Unlock(Product product)
      {
          _InMemoryRepository.Unlock(product);
      }
  }
  ```

These steps enable the Save option within the UI:

![](images/image-55-1024x280.png)

There's not much point in saving objects if they can't be retrieved again. All persistable objects therefore have a **Search** option in the main navigation menu.

![](images/image-56.png)

This opens a simple search dialog where you can find and explore previously saved objects (coming soon).

*Copyright © 2022-2023 Envivo Software*