Q. How I can limit the access to my controller to certain roles?

Decorate your controller or actions with the annotations
```C#
// Users with Admin role can access this controller/action
[Authorize(Roles="Admin")]
```
```C#
// User with Admin **OR** Manager roles can access this controller/action
[Authorize(Roles="Admin, Manager")] 
```
```C#
// Users with Admin **AND** Manager roles can access this controller/action
[Authorize(Roles="Admin"]
[Authorize(Roles="Manager"] 
```