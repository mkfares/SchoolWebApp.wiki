# How to login with username instead of email address?

1. In /Models/AccountViewModels/LoginViewModel class
Comment the following code
```C#
//[Required]
//[Display(Name = "Email")]
//[EmailAddress]
//public string Email { get; set; }
```
Add the following code
```C#
[Required]
[Display(Name ="User Name")]
public string UserName { get; set; }
```
2. In /Models/AccountViewModels/RegisterViewModels class
Add the following code
```C#
[Required]
[Display(Name ="User Name")]
public string UserName { get; set; }
```
3. In /Controllers/AccountController/Login (Post Action)
Change the parameter mode.Email to model.UserName
```C#
var result = await SignInManager.PasswordSignInAsync(model.UserName, model.Password, model.RememberMe, shouldLockout: false);
```
4. In /Controllers/AccountController/Register (Post Action)
Change UserName = model.Email to UserName = model.UserName
```C#
var user = new ApplicationUser { UserName = model.UserName, Email = model.Email };
```
5. In /Views/Account/Login.cshtml
Change all instances of Email to UserName

6. In /Views/Account/Register.cshtml
Add a new div for UserName before the Email div (Copy paste the Email div)
```C#
<div class="form-group">
    @Html.LabelFor(m => m.UserName, new { @class = "col-md-2 control-label" })
    <div class="col-md-10">
        @Html.TextBoxFor(m => m.UserName, new { @class = "form-control" })
    </div>
</div>
```
7. Change any code you added such as the view model classes, conrollers and views
8. Test registration and login views