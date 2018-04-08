# Documentation about DateTime Data Type

[DateTime Date Type](https://docs.microsoft.com/en-us/dotnet/api/system.datetime?view=netframework-4.7.2)

[Parsing Strings to Dates](https://docs.microsoft.com/en-us/dotnet/standard/base-types/parsing-datetime)

[Standard Date and Time Format Strings](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings)

[Choosing between DateTime DateTimeOffset TimeSpan](https://docs.microsoft.com/en-us/dotnet/standard/datetime/choosing-between-datetime)

# Using JQuery UI Datepicker
   Note: JQuery UI and JQuery are different things. The JQuery UI has many plugins such as datepicker, dialog, tooltip, etc.

1. Install Jquery.UI.Combined from Nuget Package Manager

2. Add the script and style bundles to /App_Start/BundleConfig.cs
   
3. Add the bundles to the /Views/Shared/_layout.cshtml file 

4. Using JQuey Datepicker plugin
JQuery datepicker UI plugin is a uniform way to enter date and time across browsers.
First you need to comment any annotation related to date and time in your model definitions.
```C#
//[DataType(DataType.Date)]
[DisplayFormat(DataFormatString = "{0:yyyy-MM-dd}", ApplyFormatInEditMode = true)]
[Display(Name = "Creation Date")]
public DateTime CreationDate { get; set; }
```
Example: /Views/Department/Create.cshtml and Edit.cshtml

5. Add the script to the view file by adding the following script in the script section in the view file:
```JavaScript
@section Scripts {
    ...
    <script type="text/javascript">
        $(document).ready(function () {
            $('input[type=datetime]').datepicker();
        });
    </script>
}
```
Note on date format: 
The standard date format is The RFC 3339/ISO 8601 YYYY-MM-DD. Other formats may work or not depends on the browser.

datepicker plugin has many options such as minimum date, max date, date range (start - end)

Check documentation of datepicker

[Datepicker Doc](http://jqueryui.com/datepicker)

[Datepicker Options](http://api.jqueryui.com/datepicker/)

6. To test this feature, go to /Department/Create or /Department/Edit