# Create a Model Explorer project

This is the main executable that starts the interactive prototype.

1. Create a new **Windows Forms** project (target **.NET 6.0 – Long Term Support**):  
    ![](images/image-13.png)
2. Right-click this project in your solution explorer, and select **Set as Startup Project**
3. Add a reference to **Fresnel.Bootstrap.DLL**
4. Add a reference to your _**Domain Model**_ project:![](images/image-15.png)

### Target the correct framework

- Edit the _Model Explorer_'s **csproj** file, and update the following entries:
    1. `<Project Sdk="Microsoft.NET.Sdk.Razor">`
    2. `<TargetFramework>net6.0-windows10.0.22000.0</TargetFramework>`

*Copyright © 2022 Envivo Software*