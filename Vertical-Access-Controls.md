The PortSwigger article [Access control vulnerabilities and privilege escalation](https://portswigger.net/web-security/access-control) article describes vertical access controls as:
<br />
> Vertical access controls are mechanisms that restrict access to sensitive functionality that is not available to other types of users. 
<br /><br />
With vertical access controls, different types of users have access to different application functions. For example, an administrator might be able to modify or delete any user's account, while an ordinary user has no access to these actions. Vertical access controls can be more fine-grained implementations of security models designed to enforce business policies such as separation of duties and least privilege.
<br />
Though there are different types of violations that fall into this category, the focus here is on vertical privilege escalation in which a user can gain access to functionality that they are not permitted to access. This is primarily an authorization issue.

Blazor supports authentication with the `AuthenticationStateProvider` service provider and authorization via the `AuthorizeView` component[^1] which accepts one or more roles (assigned as a claim in the `AuthenticationStateProvider`). The `AuthorizeView` components renders its child contents based on adherence to the specified roles.

This is a valid approach but is somewhat inflexible since the roles, whether statically or dynamically defined, associated with the child content encapsulated by the `AuthorizeView` must be known ahead of time. This dissociation between the child content being gated by the `AuthorizeView` component and the permissible roles leads to an inflexible design.

In the demo you will see that access to resources is gated by a set of permissions[^2] assigned to the authenticated user. These permissions are used to security-trim the menu system which controls feature access. The advantage of this approach is that user permissions can be modified by an administrator during typical user maintenance. Likewise, the permissions required to access a resource can be modified via an administrator portal. Application of the two permission sets is performed by the `MenuManager` resulting in a security-trimmed menu system.

Just to be clear, security-trimmed menus are a subset of the available menus. One approach to security trimming is to "hide" menu items to which the user's permission to not allow access. This approach can leak information to the client that a malicious attacker can use. Instead, the `MenuManager` builds a subset of the valid menus and this is rendered in the client.

As a side note, if an application needs to gate content similar to what `AuthorizeView` does, the user's permissions are stored in the `UserCredentials` object. For example (on an Orchestrator Tab component):
```
   @if (OrchestratorRef.UserHasPermission("AccessAll"))
   {
       <p>You have the 'AccessAll' permission</p>
   }
```

<br /><br /><br />
[^1] The `AuthorizeRouteView` component is also available to control execution flow based on the `AuthenticationStateProvider`. But this is more of a state machine component based on the state of the authentication process.

[^2] In Code420 parlance, permissions are what govern access control. Roles are a collection of permissions that can be predefined by an administrator to facilitate bulk assignment of permissions to a user. Our applications do not use roles for access control.
