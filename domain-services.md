# Domain Services

There may be occasions when some domain logic needs to exist, but may not be attributed to any specific domain object. This is where Domain Services come in – they are stateless and operate _on_ domain objects.

To create one, implement the `IDomainService` interface like so:

```csharp
using Envivo.Fresnel.ModelTypes.Services;

public class OrderDiscountDomainService : IDomainService //👈
{
    public decimal CalculateTieredDiscount(Customer customer, Order order) 
    {
        // Business Rule: VIP customers with orders over $100 get 15%, 
        // high-tier loyalty members get an additional 5%.
        if (!customer.IsVip || order.TotalAmount < 100.00m)
        {
            return 0.00m;
        }

        decimal baseDiscount = order.TotalAmount * 0.15m;

        if (customer.LoyaltyTier == LoyaltyTier.Gold)
        {
            baseDiscount += order.TotalAmount * 0.05m;
        }

        return baseDiscount;
    }
}
```

This service appears in the navigation panel, and the action appears as a sub-option:

![](images/domain-services-method.png)

Methods on Domain Services may also accept parameters and other dependencies. See the [Methods](methods) section for more information.

## Linking Domain Services directly to Objects

You will often have to use external resources as part of your business logic. These operations should NOT be part of your core domain model.
Instead, use an ![](images/domain-services-method.png).



```csharp
using Envivo.Fresnel.ModelTypes.Services;

/// <summary>
/// Used to send re-supply orders to a Supplier
/// </summary>
public class StockReplenishmentService : IDomainService<Supplier> //👈
{
    /// <summary>
    /// Identifies all low stock levels, and sends order emails to the given supplier
    /// </summary>
    public Task SendOrdersToSupplierAsync(Supplier supplier)
    {
        /// Async Domain logic goes here
        ...
    }
}
```


Domain Services can keep code clean, by maintaining separation between the **Object** (data) and the **operations** (logic).

But when exploring domain concepts with people, it helps if the actions are *visually linked directly* to the domain Objects. You can see an example of this in the [Methods with Dependencies](methods#methods-with-dependencies) section.