# Create a new prototype

1. Open a new **Visual Studio Command Prompt**, and navigate to your source code folder:
```
**********************************************************************
** Visual Studio 2022 Developer Command Prompt v17.6.0-pre.6.0
** Copyright (c) 2022 Microsoft Corporation
**********************************************************************

> cd C:\repos
```

2. Create a folder for the new prototype:
```
C:\repos> mkdir MyFresnelPrototype 👈
C:\repos> cd MyFresnelPrototype    👈
```

3. Install the template from Nuget, then use it to generate a new solution:
```
C:\repos\MyFresnelPrototype> dotnet new install Envivo.Fresnel.Templates 👈
```

```
The following template packages will be installed:
   Envivo.Fresnel.Templates

Success: Envivo.Fresnel.Templates::1.2.0 installed the following templates:
Template Name                   Short Name        Language  Tags
------------------------------  ----------------  --------  -----------------------------
Fresnel Domain Model Prototype  fresnelprototype  [C#]      WinForms/Blazor/DDD/Prototype
```

4. Create an empty prototype project:
```
c:\repos\MyFresnelPrototype> dotnet new fresnelprototype 👈
```
```
The template "Fresnel Domain Model Prototype" was created successfully.
```

You will now have a new solution in your folder:
```
c:\repos\MyFresnelPrototype> dir

Directory of c:\repos\MyFresnelPrototype

28/09/2023  19:47    <DIR>          .
28/09/2023  19:47    <DIR>          ..
28/09/2023  19:47    <DIR>          .vscode
28/09/2023  19:47    <DIR>          DesktopApp
28/09/2023  19:47    <DIR>          DomainModel
28/09/2023  19:47    <DIR>          DomainModel.Tests
28/09/2023  19:47             1,623 Fresnel.Templates.Prototype.sln
```
5. Open the project:
  - **Visual Studio users:** open the file `Fresnel.Templates.Prototype.sln`
  - **Visual Studio Code users:** open the folder `MyFresnelPrototype`
 
6. Click *Run* and you will see a basic prototype:
![](images/default-prototype-workbench.png)

You are now ready to [start building your model!](basic-development-workflow)

*Copyright © 2022-2023 Envivo Software*