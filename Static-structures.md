## Notations
In C4S the static structures represents the [C4 model notation](https://c4model.com/#Notation). It's use some attributes to draw
the shapes is as follows:

### Software System

> A software system is the highest level of abstraction and describes something that delivers value to its users, whether they are human or not. This includes the software system you are modelling, and the other software systems upon which your software system depends (or vice versa). In many cases, a software system is "owned by" a single software development team.

<table>
   <thead>
     <td width=250>Notation</td>
     <td>Example</td>
   <thead>
   <tbody>
      <tr>
        <td width=250><img src='https://c4model.com/img/notation-software-system.png' width=250></td>
        <td>

```c#
public static SoftwareSystem BankingSystem => new(
    alias: "BankingSystem",
    label: "Internet Banking System",
    description: "Allows customers to view information about their bank accounts, and make payments."
);
```  
      
</td>
      </tr>
   </tbody>
</table>

### Container

> Not Docker! In the C4 model, a container represents an application or a data store. A container is something that needs to be running in order for the overall software system to work. In real terms, a container is something like: _Server-side web application, Client-side web application, Client-side desktop application, Mobile app, Server-side console application, Serverless function, Database, Blob or content store, File system, Shell script_.

<table>
   <thead>
     <td width=250>Notation</td>
     <td>Example</td>
   <thead>
   <tbody>
      <tr>
        <td width=250><img src='https://c4model.com/img/notation-container.png' width=250></td>
        <td>

```c#
public static Container WebApp => new(
    alias: "WebApp",
    type: ContainerType.WebApplication,
    description: "Delivers the static content and the Internet banking SPA",
    technology: "C#, WebApi"
);

public static Container Spa => new(
    alias: "Spa",
    type: ContainerType.Spa,
    description: "Provides all the Internet banking functionality to cutomers via their web browser",
    technology: "JavaScript, Angular"
);
```  
      
</td>
      </tr>
   </tbody>
</table>




<img src='https://c4model.com/img/notation-person.png' width=250>