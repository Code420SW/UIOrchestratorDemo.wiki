### Overview
Security in web applications is an ever-changing battle. At Code420, the security of our SaaS applications is always top-of-mind. Our clients expect the applications they use to secure their data from unauthorized access. There are numerous security and penetration test tools out there that surface many issues. However, they are less able to detect Broken Access Control--and, more specifically, Insecure Direct Object Reference (IDOR)--issues.

The main point of this demo is to demonstrate techniques to mitigate IDOR issues but, not far behind, are data-leak issues which are also touched on. This is not to say that Code420 are security experts. We do what we can to protect our clients with an eye on evolving mitigation strategies as required.

***

### Demo Application Structure
As mentioned earlier, the demo application uses the Backend for Frontend (BFF) pattern.
- The client (browser) connects to the BFF (Blazor Server)
- The BFF relies on backend APIs to manage all business aspects of the application
- The API relies on additional external APIs as needed to support the business logic

The security concerns addressed by the demo lie between the client and BFF. It is assumed that since the developer has full control over the deployment of the BFF and API, they can easily harden against security issues. The same cannot be said about the client-BFF relationship: data sent to the client is no longer in the application's control.

Fair warning: Some of the following is opinionated.

***

### Data Leaks
This topic applies to both platform selection and how data is exposed to the client. 

Blazor Webassembly is a great platform when a constant connection to backend services is not needed or renders the application unusable. The downside is the codebase is sent to the client and therefore is vulnerable to malicious actors. Moreover, some sort of token is required to validate the conversation with the backend services. Try as they may, tokens are not immutable.

One of the advantages of using Blazor Server in the BFF patterns is that tokens are not required. SignalR is typically used and the server authenticates the channel. From [Secure ASP.NET Core Blazor Server apps](https://learn.microsoft.com/en-us/aspnet/core/blazor/security/server/?view=aspnetcore-7.0&tabs=visual-studio):

> Blazor Server differs from a traditional server-rendered web apps that make new HTTP requests with cookies on every page navigation. Authentication is checked during navigation events. However, cookies aren't involved. Cookies are only sent when making an HTTP request to a server, which isn't what happens when the user navigates in a Blazor Server app. During navigation, the user's authentication state is checked within the Blazor circuit.

This leads to another aspect of the demo. There are no page navigations. The UIOrchestrator is the sole addressable page in the application and containerizes non-addressable (lacks `@page` directives) razor pages.

The greater risk around data leaks is fully in the hands of the developer. Simply put, don't send data to the client that it doesn't need to know. 

***

### Broken Access Control
The [Open Worldwide Application Security Project (OWASP)](https://owasp.org/about/) is an open community dedicated to enabling organizations to conceive, develop, acquire, operate, and maintain applications that can be trusted. Their mission statement is: No more insecure software.

Periodically OWASP publishes their [Top 10 Web Application Security Risks](https://owasp.org/www-project-top-ten/) survey. In the 2021 survey the Broken Access Control category jumped to the top of the list.

<img width="600" alt="QWASP Top 10" src="https://github.com/Code420SW/UIOrchestratorDemo/assets/97139631/eecfc835-0967-4abf-a7bc-8fed727742a5">

This is a broad category covering 34 dimensions. PortSwigger is another source of security information. They cover Broken Access Control in simpler terms here: [Access control vulnerabilities and privilege escalation](https://portswigger.net/web-security/access-control).

The PortSwigger article defines three types of access control issues. The following discusses two of them and how the demo mitigates these issues:

#### Vertical Access Controls
The article describes vertical access controls as:
> Vertical access controls are mechanisms that restrict access to sensitive functionality that is not available to other types of users. 
<br /><br />
With vertical access controls, different types of users have access to different application functions. For example, an administrator might be able to modify or delete any user's account, while an ordinary user has no access to these actions. Vertical access controls can be more fine-grained implementations of security models designed to enforce business policies such as separation of duties and least privilege.


#### Horizontal Access Controls
The article describes horizontal access controls as:
> Horizontal access controls are mechanisms that restrict access to resources to the users who are specifically allowed to access those resources.<br /><br /> 
With horizontal access controls, different users have access to a subset of resources of the same type. For example, a banking application will allow a user to view transactions and make payments from their own accounts, but not the accounts of any other user.





