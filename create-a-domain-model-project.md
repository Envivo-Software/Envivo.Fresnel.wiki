# Create a Domain Model project

This project will contain the classes that describe your domain model (see [Building your Model](building-your-model) for more details).

1. Create a .NET **Class Library** project (target **.NET 6.0 – Long Term Support**)  
    ![](images/image-12.png)
	
3. Using the Nuget package manager, install the following packages:
    ![](images/Nuget-packages-for-Model-project.png)

3. Right-click this project in your solution explorer, and select **Properties**
4. Check **Generate a file containing API documentation**:![](images/image-19.png)

5. Create a basic entity within the model:

```csharp
using Envivo.Fresnel.DomainTypes.Interfaces;
using System;
using System.ComponentModel.DataAnnotations;

namespace MyDomainModel
{
    /// <summary>
    /// A basic object to get started
    /// </summary>
    public class MyDomainObject : IEntity
    {
        /// <summary>
        /// <inheritdoc/>
        /// </summary>
        [Key]
        public Guid Id { get; set; }

        /// <summary>
        /// A place for entering notes
        /// </summary>
        public string Notes { get; set; }
    }
}
```

*Copyright © 2022-2023 Envivo Software*