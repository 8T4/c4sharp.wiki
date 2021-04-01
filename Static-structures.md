### Abstractions

> In order to create these maps of your code, we first need a common set of abstractions to create a ubiquitous language that we can use to describe the static structure of a software system. The C4 model considers the static structures of a software system in terms of containers, components and code. And people use the software systems that we build.

In C4S the static structures represents the [C4 model notation](https://c4model.com/#Notation). It's use some attributes to draw
the shapes is as follows:

<img src='https://c4model.com/img/notation-person.png' width=250>


|Attribute|Description|Type|required|
|---------|-----------|----|--------|
|**Alias**   |The identity of structure. It's should be unique|string| true |
|**Label**   |Replace {name} on C4 Notation |string| true |
|**Description**   |Replace {Description} on C4 Notation|string| false |
|**Tags**   |Used to reference diagram attributes|string| false |


#### Software System

A software system is the highest level of abstraction and describes something that delivers value to its users,
whether they are human or not. This includes the software system you are modelling, and the other software
systems upon which your software system depends (or vice versa). In many cases, a software system is "owned by"
a single software development team.
