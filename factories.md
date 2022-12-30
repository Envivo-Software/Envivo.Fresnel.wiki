# Factories

When object construction becomes unwieldy, a dedicated Factory class can help.  
Implement your factory class by inheriting from `IFactory<T>`:

```csharp
using Envivo.Fresnel.DomainTypes.Interfaces;

public class CustomerFactory : IFactory<Customer>
{
    /// <summary>
    /// Creates a Customer complete with it's necessary properties
    /// </summary>
    /// <returns></returns>
    public Customer Create()
    {
        var customer = new Customer
        {
            Name = new NameInfo(),
            Address = new Address(),
            Phone = new PhoneNumber(),
            WebUser = new WebUser
            {
                State = UserState.New,
            },
            Account = new Account
            {
                OpenedOn = DateTime.Now,
                BillingAddress = new Address(),
            },
        };
        customer.WebUser.Customer = customer;
        customer.Account.Customer = customer;

        return customer;
    }
}
```

Whenever Fresnel needs to create an instance of a class, it will look inside the factory first. If a factory isn't found, the class' constructors are used instead.

### Factory methods that accept parameters

Factory methods may also have parameters:

```csharp
/// <summary>
/// Creates a Customer with the given name
/// </summary>
/// <param name="customerFirstName"></param>
/// <param name="customerLastName"></param>
/// <returns></returns>
public Customer CreateWithShoppingCart(string customerFirstName, string customerLastName)
{
    var customer = this.Create();
    customer.Name.FirstName = customerFirstName;
    customer.Name.LastName = customerLastName;
    customer.WebUser.ShoppingCart = new ShoppingCart();
    return customer;
}
```

These methods will appear in the navigation panel:

![](images/image-91.png)

And when the option is clicked, you would be prompted for the values:

![](images/image-79.png)

If a constructor accepts parameters that are [dependencies](dependencies), those will be injected automatically.

*Copyright © 2022-2023 Envivo Software*