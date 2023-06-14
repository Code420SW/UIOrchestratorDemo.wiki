
#### Vertical Access Controls
The article describes vertical access controls as:
> Vertical access controls are mechanisms that restrict access to sensitive functionality that is not available to other types of users. 
<br /><br />
With vertical access controls, different types of users have access to different application functions. For example, an administrator might be able to modify or delete any user's account, while an ordinary user has no access to these actions. Vertical access controls can be more fine-grained implementations of security models designed to enforce business policies such as separation of duties and least privilege.

Though there are different types of violations that fall into this category, the focus here is on vertical privilege escalation in which a user can gain access to functionality that they are not permitted to access. This is primarily an authorization issue.

Blazor supports authentication with the `AuthenticationStateProvider` service provider and authorization via the `AuthorizeView` component which accepts one or more roles (assigned as a claim in the `AuthenticationStateProvider`). The `AuthorizeView` components renders it child contents based on adherence to the specified roles.

This is a valid approach but is somewhat inflexible since the roles, whether statically or dynamically defined, associated with the child content encapsulated by the `AuthorizeView` must be known ahead of time. This dissociation between the child content being gated by the `AuthorizeView` component and the permissible roles leads to an inflexible design.

In the demo you will see that access to resources is gated by a set of permissions[^1] assigned to the authenticated user. These permissions are used to security-trim the menu system which controls feature access. The advantage of this approach is that user permissions can be modified by an administrator during typical user maintenance. Likewise, the permissions required to access a resource can be modified via an administrator portal. Application of the two permission sets is performed by the `MenuManager` resulting in a security-trimmed menu system. Furthermore, the trimmed menu system sent to the client does not provide hints to a malicious actor on potential attack vectors.

As mentioned above, the BFF stored the JWT associated with the authenticated user. The token contains a GUID identifying the user and encoded permissions. Even if an attacker intercepted the token, it is a limited attack vector. Certain API endpoints enforce permission set for access. These are invariant and are applied to administrative-type functions.
<br /><br /><br />
[^1] In Code420 parlance, permissions are what govern access control. Roles are a collection of permissions that can be predefined by an administrator to facilitate bulk assignment of permissions to a user. Our applications do not use roles for access control.