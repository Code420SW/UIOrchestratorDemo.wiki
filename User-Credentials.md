The `UserCredentials` object is responsible for maintaining the state of the user's credentials including key information such as Tenant, Roles, and Permissions. The object is registered in DI as a scoped service (basically, a singleton for each client connection) and injected where needed.

In the demo, the basic user credentials (JWT tokens and human-readable permissions) are mocked in the `UserLoginCommandHandler` method which invokes the `UserCredentials.UpdateTokens` and `UserCredentials.UpdateUserPermissions` methods.

The `UserCredentials` object is injected into the `MenuManager` in which the permissions are used to security-trim the menu system (see [Menu Manager](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Menu-System) for details).