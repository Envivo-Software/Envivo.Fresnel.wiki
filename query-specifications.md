---
# Query Specifications"
date: "2022-06-17"
---

Query Specifications provide a filtered list of objects based – unsurprisingly – on a query, and are used in a number of places within a domain.

To create one, implement the **IQuerySpecification<T>** interface. This example uses an in-memory list, but a [data store](./using-a-data-store.md) could be used instead.

```
using Envivo.Fresnel.DomainTypes.Interfaces;
using System.Collections.Generic;
using System.Linq;

public class ProductQuerySpecification : IQuerySpecification<Product>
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

    public IEnumerable<Product> GetResults()
    {
        return _Products;
    }
}
```

### Context dependent Query Filters

In many cases, the results of the query are dependent on the object currently in context. Add an overloaded **GetResults** method with a parameter that matches the object, and you can filter the data dynamically:

```
using Envivo.Fresnel.DomainTypes.Interfaces;
using System.Collections.Generic;
using System.Linq;

public class ProductQuerySpecification : IQuerySpecification<Product>
{
    private static readonly List<Product> _Products = BuildProductsForDemo();

    ...

    public IEnumerable<Product> GetResults()
    {
        return _Products;
    }

    public IEnumerable<Product> GetResults(Account customerAccount)
    {
        return 
            _Products
            .Where(p => p.Price > customerAccount.MinimumSpend)
            .ToList();
    }
}
```

*Copyright © 2022 Envivo Software*