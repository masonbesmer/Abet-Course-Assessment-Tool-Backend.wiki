This class is responsible for managing user-related endpoints in the ASP.NET Core web application. It includes methods for retrieving user information, adding users, deleting users, editing users, and adding users with roles.

GetUser() Retrieves user information for a specified EUID.
AddUser() Creates a new user with the provided information.
DeleteUser() Deletes a user's profile from the database (does not delete the user from the UNT system, only removes roles in this system).
EditUser() Updates a user with the provided information.
AddUserWithRoles() Creates a user with the provided information and assigns the specified roles to the user.