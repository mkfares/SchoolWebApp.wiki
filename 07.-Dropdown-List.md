Dropdown list in the view can be achieved using ViewBag with the following steps

1. Fill in the ViewBag with the list of items as follows:
```C#
ViewBag.DepartmentId = new SelectList(db.Departments, "Id", "Name");
```

2. Add the razor code to the corresponding view
```C#
<div class="form-group">
            @Html.LabelFor(model => model.Department, htmlAttributes: new { @class = "control-label col-md-2" })
            <div class="col-md-10">
                @Html.DropDownList("DepartmentId", null, htmlAttributes: new { @class = "form-control" })
                @Html.ValidationMessageFor(model => model.DepartmentId, "", new { @class = "text-danger" })
            </div>
        </div>
```

3. The first parameter of the Html.DropDownList("DepartmentId", ...) has to have the same name as the ViewBag.DeprtmentId. In addition, your view model should contain the property DepartmentId.

4. Example: Check the [Faculty Controller in the the Create and Edit actions](https://github.com/mkfares/SchoolWebApp/blob/3ffa82afdd0a647b296f4202a8c18fd2a6e4ccb7/SchoolWebApp/Controllers/FacultyController.cs#L116). The Faculty is using the Department DropDownList. See the Faculty create and edit views