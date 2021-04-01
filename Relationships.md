## Notation

<p align="center">
  <img src="https://c4model.com/img/notation-relationship.png" width=250/>
</p>

- Every line should represent a unidirectional relationship.
- Every line should be labelled, the label being consistent with the direction and intent of the relationship (e.g. dependency or data flow). Try to be as specific as possible with the label, ideally avoiding single words like, "Uses".
- Relationships between containers (typically these represent inter-process communication) should have a technology/protocol explicitly labelled.

## C4S Examples

In `C4S` you should use operators to specify the direction of relationship. For this, just compare C4 Structures using `>, <, >=`: 

### Forward relationship
Forward relationship with label and description

```c#
(Customer > WebApp)["Uses", "HTTPS"]
```

### Back relationship
Back relationship with label

```c#
(Customer < MailSystem)["Sends e-mails to"]
```


### forward relationship with label and description


```c#
//forward relationship with label and description
(Customer > WebApp)["Uses", "HTTPS"]

//back relationship with label
(Customer < MailSystem)["Sends e-mails to"]

//bi-direcional relationship 
(SqlDatabase >= BackendApi)["Uses", "async, JSON/HTTPS"]
//
```