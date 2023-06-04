In Code420 apps the user authorization system works in conjunction with the authentication system. When a new user is registered in the system a default set of permissions[^1] is automatically assigned. 

The authorization system utilizes roles and permissions. Permissions are fine-grained and specify the app functionality available to the user. A role is a collection of permissions and is provided as a convenience to the tenant administrator. The application does not directly utilize roles for access control; just the aggregated permissions represented by the role(s) assigned to the user.




[^1]: The tenant administrator defines the default role(s) for new users which encapsulate the default permissions.