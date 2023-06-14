
#### Horizontal Access Controls
The article describes horizontal access controls as:
> Horizontal access controls are mechanisms that restrict access to resources to the users who are specifically allowed to access those resources.<br /><br /> 
With horizontal access controls, different users have access to a subset of resources of the same type. For example, a banking application will allow a user to view transactions and make payments from their own accounts, but not the accounts of any other user.

Code420 applications support multiple tenants either in a shared or stand-alone database. A user can only access the data associated with the tenant (or tenant hierarchy) to which they are assigned. Tenant access is enforced by the API based on the GUID identifying the user.

This is not part of the demo. It is mentioned here because of the consideration it should be given in your application.