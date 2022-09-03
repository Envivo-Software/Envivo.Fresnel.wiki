# Repositories

Repositories provide a convenient facade over your persistent data store. Instead of scattering database specific code throughout your model, use Repositories to encapsulate that logic.

To create a repository, implement the **IRepository<T>** interface. The following shows a basic example:

```csharp
public class ProductRepository : IRepository<Product>
{
    private static readonly List<Product> _Products = BuildProductsForDemo();

    private static List<Product> BuildProductsForDemo()
    {
        var results = new List<Product> {
            new Product{
                Name = "Arturia Microfreak Synthesizer",
                Description = "Micro wavetable synth" },
            new Product{
                Name = "Korg Minilogue Synthesizer",
                Description = "Analog mono synth" },
            new Product{
                Name = "Korg R3 Synthesizer",
                Description = "Digital virtual analog synth" },
            new Product{
                Name = "Akai MPk-25 Midi Controller",
                Description = "25 key controller with CC and NRPN support" },
            new Product{
                Name = "Alesis Micron Synthesizer",
                Description = "Digital virtual analog synth" },
            new Product{
                Name = "Modal SKULPTsynth",
                Description = "Portable digital analog synth" },
            new Product{
                Name = "Zoom ARQ 48 Groove Box",
                Description = "Portable sequencer + synth" },
            };

        foreach (var product in results)
        {
            product.Id = Guid.NewGuid();
        }

        return results;
    }

    public IQueryable<Product> GetAll()
    {
        return _Products.AsQueryable();
    }

    public Product? Load(Guid id)
    {
        return _Products.FirstOrDefault(p => p.Id == id);
    }

    public int Save(Product product, 
                    IEnumerable<object> newObjects, 
                    IEnumerable<object> modifiedObjects, 
                    IEnumerable<object> deletedObjects)
    {
        var newProducts = newObjects.OfType<Product>();
        foreach (var prod in newProducts)
        {
            Save(prod);
        }

        var modifiedProducts = modifiedObjects.OfType<Product>();
        foreach (var prod in modifiedProducts)
        {
            Save(prod);
        }

        return newProducts.Count() + modifiedProducts.Count();
    }

    private void Save(Product product)
    {
        Delete(product);

        var copy = new Product
        {
            Id = product.Id,
            Name = product.Name,
            Description = product.Description,
            Categories = product.Categories.ToList(),
            Stock = product.Stock.ToList(),
            Supplier = product.Supplier,
        };
        _Products.Add(copy);
    }

    public void Delete(Product product)
    {
        var match = _Products.FirstOrDefault(p => p.Id == product.Id);
        if (match != null)
        {
            _Products.Remove(match);
        }
    }
}
```

You can inject this repository into any other dependency, and thus guarantee data access via this centralised class.

In the following example, we refactored the **ProductQuerySpecification** (from the [Query Specifications](query-specifications) section) to use **ProductRepository**, instead of using an internal list:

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

*Copyright © 2022 Envivo Software*