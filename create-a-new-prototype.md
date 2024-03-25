# Create a new prototype

1. Open a new **DotNet Command Prompt** (or shell), and navigate to your source code folder:
```
> cd <my_repo_folder>
```

2. Create a folder for the new prototype:
```
> mkdir MyFresnelPrototype 👈
> cd MyFresnelPrototype    👈
```

3. Install the template from Nuget, then use it to generate a new solution:
```
> dotnet new install Envivo.Fresnel.Templates 👈
```

```
The following template packages will be installed:
   Envivo.Fresnel.Templates

Success: Envivo.Fresnel.Templates::2.3.0 installed the following templates:
Template Name                   Short Name                     Language     Tags
------------------------------  -----------------------------  -----------  ----------------------------
Fresnel Domain Model Prototype  fresnel-prototype-winforms     [C#]      WinForms/Blazor/DDD/Prototype
Fresnel Domain Model Prototype  fresnel-prototype-webserver    [C#]      WebServer/Blazor/DDD/Prototype
Fresnel Domain Model Prototype  fresnel-prototype-webassembly  [C#]      WebAssembly/Blazor/DDD/Prototype
```

4. Create a new prototype ([see here for the different runtime modes](choosing-runtime-mode))

```
> dotnet new fresnel-prototype-[winforms|webserver|webassembly] 👈 // choose appropriate version
```
```
The template "Fresnel Domain Model Prototype" was created successfully.
```

You will now have a new solution in your folder:
   
```
> dir

Directory of c:\repos\MyFresnelPrototype

22/03/2024  14:00    <DIR>          .
22/03/2024  14:00    <DIR>          ..
22/03/2024  14:00    <DIR>          .vscode
22/03/2024  14:00    <DIR>          AppLauncher
22/03/2024  14:00    <DIR>          DomainModel
22/03/2024  14:00    <DIR>          DomainModel.Tests
22/03/2024  14:00             2,131 Fresnel.Templates.Prototype.[runtime].sln
```


5. Open the project in your IDE:
  - **Visual Studio 2022**:
    - Open the solution file `MyFresnelPrototype\Fresnel.Templates.Prototype.[runtime].sln`
  - **Visual Studio Code**: 
    - Open the folder `MyFresnelPrototype`
 - **JetBrains Rider**: 
    - Open the folder `MyFresnelPrototype`

6. Hit *Run* and you will see a basic prototype:
   
![](images/default-prototype-workbench.png)
