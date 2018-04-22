You may start your database with sample data such as the list of departments, categories of products, types of emplyees etc.

To seed your database, insert data in [/Migrations/Configurations.cs/Seed()](https://github.com/mkfares/SchoolWebApp/blob/3ffa82afdd0a647b296f4202a8c18fd2a6e4ccb7/SchoolWebApp/Migrations/Configuration.cs#L70) methods. 

Seeding the users and roles has to be done through the usermanager and role manager (see admin example).

The method AddOrUpdate() is used in case the data already exists, so it will be updated.

AddOrUpdate method rules:
- The property should not be a primary key with identity
- The values of the property should be unique