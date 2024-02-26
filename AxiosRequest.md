The AxiosRequest class contains nested classes that define the structure of requests used in your API. These classes include requests for login, role management (creating, adding, removing, and deleting roles), user management (editing and deleting users), and getting users by role. Using these nested classes helps ensure consistency and clarity in the API request payloads.

    Login: Used for login requests, containing euid (employee ID) and password fields.

    CreateRole: Used for creating a role, containing a Role object.

    AddRoleToUser: Used for adding a role to a user, containing EUID and roleName fields.

    GetUsersByRole: Used for getting users by role, containing a roleName field.

    DeleteRole: Used for deleting a role, containing a roleName field.

    RemoveRoleFromUser: Used for removing a role from a user, containing EUID and roleName fields.

    EditUser: Used for editing user information, containing EUID and NewUserInfo (a User object) fields.

    DeleteUser: Used for deleting a user, containing an euid field.