Q. How I can limit the access to my controller to certain roles?

Decorate your controller or actions with the annotations

Users with Admin role can access this controller/action
```C#
[Authorize(Roles="Admin")]
```

User with Admin **OR** Manager roles can access this controller/action
```C#
[Authorize(Roles="Admin, Manager")] 
```

Users with Admin **AND** Manager roles can access this controller/action
```C#
[Authorize(Roles="Admin"]
[Authorize(Roles="Manager"] 
```