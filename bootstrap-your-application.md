# Bootstrap your application

Within your [Model Explorer](create-a-model-explorer-project) project, change `program.cs` to the following:

## WinForms:

```csharp
using DomainModel;
using Envivo.Fresnel.Bootstrap.WinForms;
using Envivo.Fresnel.Features;
using Microsoft.Extensions.DependencyInjection;
using System;
using System.Threading;
using System.Windows.Forms;

// WinForms needs STA:
Thread.CurrentThread.SetApartmentState(ApartmentState.Unknown);
Thread.CurrentThread.SetApartmentState(ApartmentState.STA);

ApplicationConfiguration.Initialize();

var myDomainClass = typeof(MyAggregateRoot);

var mainForm =
    new BlazorWinFormBuilder()
    .WithModelAssembly(myDomainClass.Assembly)
    .WithFeature(Feature.UI_DoodleMode, FeatureState.On)
    .WithFileLogging()
    .WithServices(new ServiceCollection())
    .Build(args);

Application.Run(mainForm);
```

## WebServer + Streaming:
```csharp
using DomainModel;
using Envivo.Fresnel.Bootstrap.WebServer;
using Envivo.Fresnel.Features;
using Microsoft.Extensions.DependencyInjection;

var myDomainClass = typeof(MyAggregateRoot);

var app =
    new ServerApplicationBuilder()
    .WithModelAssembly(myDomainClass.Assembly)
    .WithFeature(Feature.UI_DoodleMode, FeatureState.On)
    .WithFileLogging()
    .Build(args);

await app.RunAsync();
```

## WebAssembly:
```csharp
using DomainModel;
using Envivo.Fresnel.Bootstrap.WebAssembly;
using Envivo.Fresnel.Features;

var myDomainClass = typeof(MyAggregateRoot);

var app =
    new WebAssemblyHostBuilder()
    .WithModelAssembly(myDomainClass.Assembly)
    .WithFeature(Feature.UI_DoodleMode, FeatureState.On)
    .WithFileLogging()
    .Build(args);

await app.RunAsync();
```

Run this application, and you should see an empty workbench.