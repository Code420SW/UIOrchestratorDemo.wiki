
#### Horizontal Access Controls
The PortSwigger article [Access control vulnerabilities and privilege escalation](https://portswigger.net/web-security/access-control) article describes horizontal access controls as:
<br />
> Horizontal access controls are mechanisms that restrict access to resources to the users who are specifically allowed to access those resources.<br /><br /> 
With horizontal access controls, different users have access to a subset of resources of the same type. For example, a banking application will allow a user to view transactions and make payments from their own accounts, but not the accounts of any other user.
<br />
Code420 applications support multiple tenants either in a shared or stand-alone database. A user can only access the data associated with the tenant (or tenant hierarchy) to which they are assigned. Tenant access is enforced by the API based on the GUID identifying the user. This mitigates cross-tenant data leaks. Consider a banking app. A lack of horizontal access control means I can access elements of an account belonging to someone else. In our apps, these accounts are different tenants (actually sub-tenants).

Intra-tenant data leaks are something to be considered. Our applications don't assign fine-grained permissions to objects. Objects are related to functional elements of the application and access control is at the functional level.