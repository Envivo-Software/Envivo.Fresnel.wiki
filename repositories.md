# Repositories

Repositories provide a convenient facade over your persistent data store. Instead of scattering database specific code throughout your model, use Repositories to encapsulate that logic.

To create a repository, implement the `IRepository<T>` interface. The following shows a simple example that keeps the objects in memory:

```csharp
/// <summary>
/// Repository for managing Products in a data store
/// </summary>
public class ProductRepository : IRepository<Product>
{
    private static readonly InMemoryRepository<Product> _InMemoryRepository = new InMemoryRepository<Product>(BuildProductsForDemo());

    private static List<Product> BuildProductsForDemo()
    {
        var results = new List<Product> {
            new Product{
                Name = "Arturia Microfreak Synthesizer",
                Description = "Micro wavetable synth",
                Price= 299
            },
            new Product{
                Name = "Korg Monologue Synthesizer",
                Description = "Analog mono synth",
                Price= 149
                },
            new Product{
                Name = "Korg R3 Synthesizer",
                Description = "Digital virtual analog synth",
                Price= 249
                },
            new Product{
                Name = "Akai MPK-25 Midi Controller",
                Description = "25 key controller with CC and NRPN support",
                Price= 49
                },
            new Product{
                Name = "Alesis Micron Synthesizer",
                Description = "Digital virtual analog synth",
                Price= 239
                },
            new Product{
                Name = "Modal SKULPT Synth",
                Description = "Portable digital analog synth",
                Price= 99
                },
            new Product{
                Name = "Zoom ARQ 48 Groove Box",
                Description = "Portable sequencer + synth",
                Price= 349
                },
        };

        foreach (var product in results)
        {
            product.Id = Guid.NewGuid();
        }

        return results;
    }

    /// <summary>
    /// <inheritdoc/>
    /// </summary>
    /// <returns></returns>
    public IQueryable<Product> GetAll()
    {
        return _InMemoryRepository.GetAll();
    }

    /// <summary>
    /// <inheritdoc/>
    /// </summary>
    /// <returns></returns>
    public Product? Load(Guid id)
    {
        return _InMemoryRepository.Load(id);
    }

    /// <summary>
    /// <inheritdoc/>
    /// </summary>
    /// <returns></returns>
    public int Save(Product product, IEnumerable<object> newObjects, IEnumerable<object> modifiedObjects, IEnumerable<object> deletedObjects)
    {
        return _InMemoryRepository.Save(product, newObjects, modifiedObjects, deletedObjects);
    }

    /// <summary>
    /// <inheritdoc/>
    /// </summary>
    /// <returns></returns>
    public void Delete(Product product)
    {
        _InMemoryRepository.Delete(product);
    }

    /// <summary>
    /// <inheritdoc/>
    /// </summary>
    /// <returns></returns>
    public IAggregateLock? Lock(Product product)
    {
        return _InMemoryRepository.Lock(product);
    }

    /// <summary>
    /// <inheritdoc/>
    /// </summary>
    /// <returns></returns>
    public void Unlock(Product product)
    {
        _InMemoryRepository.Unlock(product);
    }
}
```

You can inject this repository into any other dependency, and thus guarantee data access via this centralised class.

In the following example, we refactored the `ProductQuerySpecification` (from the [Query Specifications](query-specifications) section) to use `ProductRepository`, instead of using an internal list:

```csharp
public class ProductQuerySpecification : IQuerySpecification<Product>
{
    private readonly IRepository<Product> _ProductRepo;

    public ProductQuerySpecification(IRepository<Product> productRepo)
    {
        _ProductRepo = productRepo;
    }

    public IEnumerable<Product> GetResults()
    {
        return _ProductRepo.GetAll();
    }

    public IEnumerable<Product> GetResults(Account customerAccount)
    {
        return 
            _ProductRepo.GetAll()
            .Where(p => p.Price > customerAccount.MinimumSpend)
            .ToList();
    }
}
```

*Copyright © 2022-2023 Envivo Software*