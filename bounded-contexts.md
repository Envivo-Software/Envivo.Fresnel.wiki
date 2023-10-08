# Bounded Contexts

Ideally, each Bounded Context (BC) is mapped to a single .NET assembly (i.e. .NET project). For simpler models, you probably only need a single assembly.

**Step 1:** Open your [Domain Model](create-a-model-explorer-project) project

**Step 2:** Add a reference to each of your domain assemblies:

![](images/bounded-contexts-project-references.png)

**Step 3:** Register each domain assembly in your [bootstrapper](bootstrap-your-application) code using `WithModelAssembly`:

```csharp
using Envivo.Fresnel.Bootstrap.WinForms;
using Microsoft.Extensions.DependencyInjection;
using System.Threading;
using System.Windows.Forms;

// WinForms needs STA:
Thread.CurrentThread.SetApartmentState(ApartmentState.Unknown);
Thread.CurrentThread.SetApartmentState(ApartmentState.STA);

ApplicationConfiguration.Initialize();

var serviceCollection = new ServiceCollection();
// Register your own dependencies here

var typeFromBoundedContext1 = typeof(Acme.OnlineShopping.CustomerAccounts.Customer);
var typeFromBoundedContext2 = typeof(SampleModelForDocs.BasicPropertyTypes);

var mainForm =
	new BlazorWinFormBuilder()
	.WithServices(serviceCollection)
	.WithModelAssembly(typeFromBoundedContext1.Assembly) //👈
	.WithModelAssembly(typeFromBoundedContext2.Assembly) //👈
	.Build();
	
Application.Run(mainForm);
	
```

## 💡 Developer Tips

### Try to keep things simple

When starting out, consider using just a single assembly to keep things simple and fast. Refactor into multiple assemblies when the domain model gets larger and more complicated.

### Watch out for dependencies between Bounded Contexts

Refrain from creating dependencies between your BCs/assemblies. If you discover dependencies between them, you may need a _messaging system_ to handle the communications (possibly using _messages buses_ and/or _microservices_)

Fresnel does not include a messaging mechanism, so try libraries such as [MediatR](https://github.com/jbogard/MediatR) to simulate the communications.

*Copyright © 2022-2023 Envivo Software*