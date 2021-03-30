### Creating basic structure

C4S diagrams have a basic structure containing a Title, a set of [C4 structures]() and their [Relationships]().
As shown in following code:

```c#
var diagram = new <Diagram Type>
{
    Title = "...",
    Structures = new Structure[] { },
    Relationships = new Relationship[]{ }
};

```

### Saving Diagrama
To save or to export (to png) your diagrams, you can use the PlantumlFile class.

```c#

PlantumlFile.Save(diagram);
PlantumlFile.Export(diagram);
```

### C4 Elements

Learn more about [C4 structures]() and their [Relationships]()