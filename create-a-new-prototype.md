# Create a new prototype

Open a new **Visual Studio Command Prompt**, and navigate to your source code folder:
```
**********************************************************************
** Visual Studio 2022 Developer Command Prompt v17.6.0-pre.6.0
** Copyright (c) 2022 Microsoft Corporation
**********************************************************************

> cd C:\repos
```

Now create a folder for the new prototype:
```
C:\repos> mkdir MyFresnelPrototype
C:\repos> cd MyFresnelPrototype
```

Install the template from Nuget, then use it to generate a new solution:
```
C:\repos\MyFresnelPrototype> dotnet new install Envivo.Fresnel.Prototype.Template
```

```
The following template packages will be installed:
   Envivo.Fresnel.Prototype.Template

Success: Envivo.Fresnel.Templates::1.0.0 installed the following templates:
Template Name                   Short Name        Language  Tags
------------------------------  ----------------  --------  -----------------------------
Fresnel Domain Model Prototype  fresnelprototype  [C#]      WinForms/Blazor/DDD/Prototype
```

And finally create the empty prototype:
```
c:\repos\MyFresnelPrototype> dotnet new fresnelprototype
```
```
The template "Fresnel Domain Model Prototype" was created successfully.
```

You will now have a new solution in your folder:
```
c:\repos\MyFresnelPrototype> dir

Directory of c:\repos\MyFresnelPrototype

07/05/2023  13:44    <DIR>          .
07/05/2023  13:44    <DIR>          ..
07/05/2023  13:44    <DIR>          DesktopApp
07/05/2023  13:44    <DIR>          DomainModel
07/05/2023  13:44             1,623 Fresnel.Templates.Prototype.sln
```
Open **Fresnel.Templates.Prototype.sln** in Visual Studio, run it, and you will see a basic prototype:
![](images/default-prototype-workbench.png)

You are now ready to [start building your model!](basic-development-workflow)

*Copyright © 2022-2023 Envivo Software*