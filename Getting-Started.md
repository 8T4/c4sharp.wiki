`C4Sharp` is a .net library for building C4 Diagrams. Learn what C4S is all about on our [homepage](https://github.com/8T4/c4sharp/wiki) or in the [tutorial](https://github.com/8T4/c4sharp/wiki/Tutorial).

### Installation
This package is available through Nuget Packages: https://www.nuget.org/packages/C4Sharp

| Package |  Version | Downloads |
| ------- | ----- | ----- |
| `C4Sharp` | [![NuGet](https://img.shields.io/nuget/v/C4Sharp.svg)](https://www.nuget.org/packages/C4Sharp) | [![Nuget](https://img.shields.io/nuget/dt/C4Sharp.svg)](https://www.nuget.org/packages/C4Sharp) |


**Nuget**
```
Install-Package C4Sharp
```

**.NET CLI**
```
dotnet add package C4Sharp
```

### Dependencies

You need these things to run C4Sharp:
- [.NET Standard 50+](https://dotnet.microsoft.com/download/dotnet)
- [Java](https://www.java.com/en/download/)


### Creating basic structure

C4S diagrams have a basic structure containing a Title, a set of [C4 structures](https://github.com/8T4/c4sharp/wiki/Static-structures) and their [Relationships](https://github.com/8T4/c4sharp/wiki/Relationships).
As shown in following code:

```c#

//Person
public static Person Customer => new Person("customer", "Personal Banking Customer")
{
    Description = "..."
};

// Systems
public static SoftwareSystem BankingSystem => new SoftwareSystem("BankingSystem", "Internet Banking System")
{
    Description = "..."
};

public static SoftwareSystem Mainframe => new SoftwareSystem("Mainframe", "Mainframe Banking System")
{
    Description = "...",
    Boundary = Boundary.External
};

public static SoftwareSystem MailSystem => new SoftwareSystem("MailSystem", "E-mail system")
{
    Description = "...",
    Boundary = Boundary.External
};


var diagram = new ContextDiagram
{
    Title = "System Context diagram for Internet Banking System",
    Structures = new Structure[]
    {
        Customer,
        BankingSystem,
        Mainframe,
        MailSystem
    },
    Relationships = new []
    {
        (Customer > BankingSystem),
        (Customer < MailSystem)["Sends e-mails to"],
        (BankingSystem > MailSystem)["Sends e-mails", "SMTP"][Neighbor],
        (BankingSystem > Mainframe),
    }
};

```

### Saving Diagrama
For saving your diagram:

```c#

private static void Main()
{
    var diagrams = new Diagram[]
    {
        new ContextDiagram { ... },
        new ContainerDiagram { ... },
        new ComponentDiagram { ... },
        new DeploymentDiagram { ... },
        new EnterpriseDiagram { ... },
    };

    new PlantumlSession()
        .UseDiagramImageBuilder() // To generate PNG Files
        .UseDiagramSvgImageBuilder() // To generate SVG Files
        .UseStandardLibraryBaseUrl() // To use C4-Planguml Library from their github
        .Export(diagrams);
}
```

the result shoul be:

<img width="637" alt="Screen Shot 2021-11-17 at 21 07 33" src="https://user-images.githubusercontent.com/357114/142302080-4a561534-9ab4-47ff-8251-4be73661900f.png">

The resource files are saved separately from your diagram files into `.c4s` folder. See more in our [sample code](https://github.com/8T4/c4sharp/tree/main/samples/C4Sharp.Sample)
