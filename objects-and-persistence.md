# Objects and Persistence

By default, all objects are _transient_ – they only exist in memory. To allow instances to be saved to a [data store](using-a-data-store), add the `System.ComponentModel.DataAnnotations.KeyAttribute` to the `Id` property.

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

This allows you to save from the UI:

![](images/image-55-1024x280.png)

There's not much point in saving objects if they can't be retrieved again. All persistable objects therefore have a **Search** option in the main navigation menu.

![](images/image-56.png)

This opens a simple search dialog where you can find and explore previously saved objects (coming soon).

*Copyright © 2022-2023 Envivo Software*