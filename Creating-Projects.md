##Creating Projects##
For creating projects, the user must have appropriate [project privileges](Project_Privileges).

Next steps need to create a project in Database:

1. Select owner user from database.
2. Create and save a new project.
3. Select an "admin" role from the Project_Role table.
4. Create relation "User_Project" with admin user.

If any step will fail, then all changes must be revert.