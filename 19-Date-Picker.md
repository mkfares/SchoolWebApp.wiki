To have a datepicker for properties of type date, you need to decorate your property in the view model class with the following annotations:
```C#
public class EmployeeViewModel
{
        [DataType(DataType.Date)]
        [DisplayFormat(DataFormatString = "{0:dd/MM/yyyy}", ApplyFormatInEditMode = true)]
        [Display(Name ="Date of Birth")]
        public DateTime DateOfBirth { get; set; }
}
```
See more [examples of date and time formats](http://www.csharp-examples.net/string-format-datetime/)