1.  Create the AutoMapperConfig.cs file in App_Start folder

Copy the following code while updating the namespaces and the mappings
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
2.  In the Global.asax file, add the following code at the end of the method Application_Start()
```C#
// Register AutoMapper when the app starts
AutoMapperConfig.RegisterMappings();
```
3. Use the AutoMapper in your Controllers
```C#
// Copy the properties of the employee object into the properties of model object
EmployeeViewModel model = Mapper.Map<EmployeeViewModel>(employee);
```