### Overview
Security in web applications is an ever-changing battle. At Code420, the security of our SaaS applications is always top-of-mind. Our clients expect the applications they use to secure their data from unauthorized access. There are numerous security and penetration test tools out there that surface many issues. However, they are less able to detect Broken Access Control--and, more specifically, Insecure Direct Object Reference (IDOR)--issues.

The main point of this demo is to demonstrate techniques to mitigate IDOR issues but, not far behind, are data-leak issues which are also touched on. This is not to say that Code420 are security experts. We do what we can to protect our clients with an eye on evolving mitigation strategies as required.

***

### Demo Application Structure
As mentioned earlier, the demo application uses the Backend for Frontend (BFF) pattern.
- The client (browser) connects to the BFF (Blazor Server)
- The BFF is responsible for UI-related concerns and relies on backend APIs to manage all business aspects of the application
- The API relies on additional external APIs as needed to support the business logic
- Each BFF session (one per client) stores a JSON Web Token (JWT) reflecting an authenticated user's permission.

The security concerns addressed by the demo lie between the client and BFF. It is assumed that since the developer has full control over the deployment of the BFF and API, they can easily harden against security issues. The same cannot be said about the client-BFF relationship: data sent to the client is no longer in the application's control.

Fair warning: Some of the following is opinionated.

***

### Data Leaks
This topic applies to both platform selection and how data is exposed to the client. 

Blazor Webassembly is a great platform when a constant connection to backend services is not needed or renders the application unusable. The downside is the codebase is sent to the client and therefore is vulnerable to malicious actors. Moreover, some sort of token is required to validate the conversation with the backend services. Try as they may, tokens are not immutable.

One of the advantages of using Blazor Server in the BFF patterns is that tokens are not required. SignalR is typically used and the server authenticates the channel. From [Secure ASP.NET Core Blazor Server apps](https://learn.microsoft.com/en-us/aspnet/core/blazor/security/server/?view=aspnetcore-7.0&tabs=visual-studio):

> Blazor Server differs from a traditional server-rendered web apps that make new HTTP requests with cookies on every page navigation. Authentication is checked during navigation events. However, cookies aren't involved. Cookies are only sent when making an HTTP request to a server, which isn't what happens when the user navigates in a Blazor Server app. During navigation, the user's authentication state is checked within the Blazor circuit.

This leads to another aspect of the demo. There are no page navigations. The UIOrchestrator is the sole addressable page in the application and containerizes non-addressable (lacks `@page` directives) razor pages. That means that the BFF does not send any tokens to the client. The JWT associated with a client is stored on the BFF and used to validate the conversation between the BFF and the API.

The greater risk around data leaks is fully in the hands of the developer. Simply put, don't send data to the client that it doesn't need to know. 

***

### Broken Access Control
The [Open Worldwide Application Security Project (OWASP)](https://owasp.org/about/) is an open community dedicated to enabling organizations to conceive, develop, acquire, operate, and maintain applications that can be trusted. Their mission statement is: No more insecure software.

Periodically OWASP publishes their [Top 10 Web Application Security Risks](https://owasp.org/www-project-top-ten/) survey. In the 2021 survey the Broken Access Control category jumped to the top of the list.

<img width="600" alt="OWASP Top 10" src="https://github.com/Code420SW/UIOrchestratorDemo/assets/97139631/eecfc835-0967-4abf-a7bc-8fed727742a5">

This is a broad category covering 34 dimensions. PortSwigger is another source of security information. They cover Broken Access Control in simpler terms here: [Access control vulnerabilities and privilege escalation](https://portswigger.net/web-security/access-control).

The PortSwigger article defines three types of access control issues. The following discusses two of them and how the demo mitigates these issues:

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

#### Horizontal Access Controls
The article describes horizontal access controls as:
> Horizontal access controls are mechanisms that restrict access to resources to the users who are specifically allowed to access those resources.<br /><br /> 
With horizontal access controls, different users have access to a subset of resources of the same type. For example, a banking application will allow a user to view transactions and make payments from their own accounts, but not the accounts of any other user.

Code420 applications support multiple tenants either in a shared or stand-alone database. A user can only access the data associated with the tenant (or tenant hierarchy) to which they are assigned. Tenant access is enforced by the API based on the GUID identifying the user.

This is not part of the demo. It is mentioned here because of the consideration it should be given in your application.

***

### Insecure Direct Object Reference (IDOR)
This is the fuzziest and less commonly addressed vulnerability since it pits the creativity of the attacker to construct something from the data elements exposed by the client. These elements include:
- code
- tokens
- items saved to the browser store
- component data

Here is a mind map of all types of IDOR attack techniques:
![IDOR Techniques](https://github.com/Code420SW/UIOrchestratorDemo/assets/97139631/8c790e05-dd56-4d6b-9b6f-ded74740cbb3)
<img width="600" alt="IDOR Techniques" src="https://github.com/Code420SW/UIOrchestratorDemo/assets/97139631/8c790e05-dd56-4d6b-9b6f-ded74740cbb3">





<br /><br /><br />
[^1] In Code420 parlance, permissions are what govern access control. Roles are a collection of permissions that can be predefined by an administrator to facilitate bulk assignment of permissions to a user. Our applications do not use roles for access control.

