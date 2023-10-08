# Subdomains

Subdomains are represented by **namespaces** within your code. For all concepts relating to a subdomain, add the corresponding classes to the appropriate namespace.

The UI will show namespaces as sections, and their classes as sub-items:

![](images/subdomain-namespaces.png)

In the above example, we have several subdomains, including _Contacts_, _Customer Accounts_, _Shopping_, and _Stock_. The classes related to each subdomain can be expanded further, to show their available operations.

## 💡 Developer Tips

Ensure all namespaces have the same root prefix, otherwise some classes may not appear where expected:

```csharp
namespace Acme.Contacts
namespace Acme.CustomerAccounts
```

*Copyright © 2022-2023 Envivo Software*