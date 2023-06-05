The `UserCredentials` object is responsible for maintaining the state of the user's credentials including key information such as Tenant, Roles, and Permissions. The object is registered in DI as a scoped service (basically, a singleton for each client connection) and injected where needed.

In the demo