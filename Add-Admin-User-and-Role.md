Q. How to add an admin role with an admin user?
1. Enable migrations to create the Migrations folder
Open the Package Manager Console and type the command
PMC> Enable-Migrations

2. Add the following code to the Seed method in the /Migrations/Configuration.cs file

([Example of Code](https://github.com/mkfares/SchoolWebApp/blob/5d05bfa09e3cd34f7fdc8e2a6ca821ed9d62b38f/SchoolWebApp/Migrations/Configuration.cs#L15)