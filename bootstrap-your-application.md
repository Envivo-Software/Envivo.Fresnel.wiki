# Bootstrap your application

Within your [Model Explorer](create-a-model-explorer-project) project, change `program.cs` to the following:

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

Type myDomainClass = typeof(MyDomainModel.MyDomainObject);
Form mainForm =
	 new BlazorWinFormBuilder()
	 .WithServices(serviceCollection)
	 .WithModelAssembly(myDomainClass.Assembly)
	 .Build();

Application.Run(mainForm);
```

Run this application, and you should see an empty workbench.

*Copyright © 2022-2023 Envivo Software*