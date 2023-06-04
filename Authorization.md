In Code420 apps the user authorization system works in conjunction with the authentication system. When a new user is registered in the system a default set of permissions[^1] is automatically assigned. 

The authorization system utilizes roles and permissions. Permissions are fine-grained and specify the application functionality available to the user. A role is a collection of permissions and is provided as a convenience to the tenant administrator. The application does not directly utilize roles for access control; just the aggregated permissions represented by the role(s) assigned to the user.

As noted in the [Authentication](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Authentication) section, the backend API returns a JWT for a authenticated user that contains the token and the permissions assigned to the user as an encoded value. Since the application domain logic is handled solely by the backend, Blazor Server does not know how to decode the permissions. (The permissions are present in the JWT so that the API endpoints can validate access control.)

The Blazor Server must query the backend to get key information about the authenticated user. This key information is maintained in the `UserCredentials` object and includes a list of human-readable permissions. It should be noted that the Role(s) and Tenant for the user (also maintained in `UserCredentials`) are not used to enforce access control.

In this demo there are two predefined credentials (accessall@test.com and permission1@test.com) which assign the AccessAll and Permission_1 permissions, respectively. Any other email address used to log into the demo will be assigned the Permission_2 permissions. All of this is mocked in the `UserLoginCommandHandler` method

<br /><br /><br />
[^1]: The tenant administrator defines the default role(s) for new users which encapsulate the default permissions.