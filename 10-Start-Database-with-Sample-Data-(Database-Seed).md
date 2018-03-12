You may start your database with sample data such as the list of departments, categories of products, types of emplyees etc.

To seed your database, insert data in [/Migrations/Configurations.cs/Seed()](https://github.com/mkfares/SchoolWebApp/blob/3ffa82afdd0a647b296f4202a8c18fd2a6e4ccb7/SchoolWebApp/Migrations/Configuration.cs#L70) methods. 

The method AddOrUpdate() is used in case the data already exists, so it will be updated.

You may create methods such as AddDepartments to organize your code.

Seeding the users and roles has to be done through the usermanager and role manager (see admin example).