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
Sometimes the browser does not display the date picket, in this case, add the type="date" in the view for the date property.
```C#
<div class="form-group">
  @Html.LabelFor(model => model.RequestDate, htmlAttributes: new { @class = "control-label col-md-2" })
  <div class="col-md-10">
            @Html.EditorFor(model => model.RequestDate, new { htmlAttributes = new { @class = "form-control", type = "date" } })
            @Html.ValidationMessageFor(model => model.RequestDate, "", new { @class = "text-danger" })
  </div>
</div>
```

See more [examples of date and time formats](http://www.csharp-examples.net/string-format-datetime/)