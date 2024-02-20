This class is responsible for managing roles. It includes methods for retrieving users by role, retrieving faculty, creating roles, deleting roles, adding roles to users, and removing roles from users. Here's a summary of the methods in the controller:

GetUsersByRole() Retrieves all users with the provided role name. Requires admin 
role for authorization.

GetFaculty() Retrieves a list of all users with roles Admin, Instructor, Coordinator, Assistant. Requires admin role for authorization.

CreateRole() Creates a role with a given role name. Requires admin role for authorization.

DeleteRole() Deletes a role by the given name. Requires admin role for authorization.

AddRoleToUser() Adds the provided role to the given user (via EUID). Requires admin role for authorization.

RemoveRoleFromUser() Removes the selected role from the selected user (via EUID). Requires admin role for authorization.