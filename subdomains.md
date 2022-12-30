# Subdomains

Subdomains are represented by **namespaces** within your code. For all concepts relating to a subdomain, add the corresponding classes to the appropriate namespace.

The UI will show subdomains as nodes, and their contents as sub-items:

![](images/image-47.png)

In the above example, we have 3 subdomains: _Acme Contacts_, _Acme Customer Accounts_, and _Acme Shopping_. The classes related to _Acme Customer Accounts_ appear as sub-items.

## Guidelines

Ensure all namespaces have the same root prefix, otherwise some classes may not appear where expected:

```csharp
namespace AcmeLtd.AcmeContacts
namespace AcmeLtd.AcmeCustomerAccounts
```

*Copyright © 2022-2023 Envivo Software*