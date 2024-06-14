# Subdomains

Subdomains are represented by **namespaces** within your code. For all concepts relating to a subdomain, add the corresponding classes to the appropriate namespace.

The UI will show namespaces as sections, and their classes as sub-items:

![](images/subdomain-namespaces.png)

In the above example, we have several subdomains, including _Contacts_, _Customer Accounts_, _Shopping_, and _Stock_. The classes related to each subdomain can be expanded further, to show their available operations.

## Namespace tooltips
You can add help documentation to namespaces. Fresnel supports the `NamespaceDoc` convention (as used by 3rd-party tools such as [Sandcastle](https://github.com/EWSoftware/SHFB) or [DocFX](https://dotnet.github.io/docfx/)).

Within the code, create a `NamespaceDoc` class like so:
```csharp
namespace Acme.OnlineShopping.Contacts
{
    /// <summary>
    /// Types of contact information for People 
    /// </summary>
    [VisualIdentifier(HtmlColour = "#335566", IconHtml = "")]
    internal class NamespaceDoc {}
}
```

The Library panel would then show this:
![](images/subdomain-namespaces-customisation.png)

## 💡 Developer Tips

Ensure all namespaces have the same root prefix, otherwise some classes may not appear where expected:

```csharp
namespace Acme.OnlineShopping.Contacts
namespace Acme.OnlineShopping.CustomerAccounts
```
