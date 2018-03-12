1. Install AutoMapper package using the Nuget Package Manager
2. Create the AutoMapperConfig.cs file in App_Start folder. Copy the following code while updating the namespaces and the mappings
```C#
using SchoolWebApp.Models;
using SchoolWebApp.ViewModels;

namespace SchoolWebApp.App_Start
{
    /// <summary>
    /// Configuration of AutoMapper class
    /// Add all the required mappings between model and view models here
    /// </summary>
    public static class AutoMapperConfig
    {
        public static void RegisterMappings()
        {
            AutoMapper.Mapper.Initialize(cfg =>
            {
                cfg.CreateMap<Employee, EmployeeViewModel>().ReverseMap();
                cfg.CreateMap<Faculty, FacultyViewModel>().ReverseMap();
            });
        }
    }
}
```
3. In the Global.asax file, add the following code at the end of the Application_Start() method
```C#
// Register AutoMapper when the app starts
AutoMapperConfig.RegisterMappings();
```
4. Use the AutoMapper in your Controllers
```C#
// Copy the properties of the employee object into the properties of model object
EmployeeViewModel model = Mapper.Map<EmployeeViewModel>(employee);
```
5. Read the [AutoMapper](http://automapper.org/) documentation for advanced topics