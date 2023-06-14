### Overview
This topic applies to both platform selection and how data is exposed to the client. One data is sent to the browser it is no longer in control of the application.

Data leaks take many forms:
- the codebase
- security tokens
- component data
- query parameters 

Blazor Webassembly is a great platform when a constant connection to backend services is not needed nor renders the application unusable. The downside is the codebase is sent to the client and therefore is vulnerable to malicious actors. Moreover, some sort of token is required to validate the conversation with the backend services.

Web applications typically use a token (e.g., cookie, JWT) to authenticate the connection/conversation with backend services. Token security is generally good but always bear in mind that tokens are not immutable. Mutation detection is good and backend services have many tools to detect invalid tokens. The real concern about tokens, in the context of data leaks, is the data exposed by the token. Tokens are not a DTO. Take care about the data contained in a token (`"admin": true` is bad).

Data must be passed from the application to the client and, sticking with the Blazor theme, the data is rendered by one or more components rendered on a razor page. While the simplest path may be to send an entire model to a component, think about the data elements that are really needed. Even though the component may render part of the data, the unrendered data may be visible to someone spelunking through the browser. Does any of the unneeded data provide information to a malicious actor they shouldn't have (e.g., sensitive data)?

Query parameters are passed through the URL as a mechanism for passing data to another SPA. For example, a page listing all users with an "Edit" button associated with each user, will navigate to an "Edit User" page. Many times the user record to be edited is referenced by a user ID which is passed as a query parameter so the subsequent page knows what to do. This ID value provides a malicious actor:
- An idea about the structure of references in your application
- The ability to edit the parameter (Does the "admin" user have an ID = 1?).

It is common that data references are tied to repository primary keys. Consider assigning "alias" IDs to sensitive data elements--retain the repository-assigned key but also use a GUID. In the client, the GUID is exposed and used for reference as in the example above. But it will make it hard to guess another user's GUID.

***

### How the Demo Addresses the Issue

One of the advantages of using Blazor Server in the BFF pattern is that tokens are not required. SignalR is typically used and the server authenticates the channel. From [Secure ASP.NET Core Blazor Server apps](https://learn.microsoft.com/en-us/aspnet/core/blazor/security/server/?view=aspnetcore-7.0&tabs=visual-studio):

> Blazor Server differs from a traditional server-rendered web apps that make new HTTP requests with cookies on every page navigation. Authentication is checked during navigation events. However, cookies aren't involved. Cookies are only sent when making an HTTP request to a server, which isn't what happens when the user navigates in a Blazor Server app. During navigation, the user's authentication state is checked within the Blazor circuit.

This leads to another aspect of the demo. There are no page navigations. The UIOrchestrator is the sole addressable page in the application and containerizes non-addressable (lacks `@page` directives) razor pages. That means that the BFF does not send any tokens to the client. The JWT associated with a client is stored on the BFF and used to validate the conversation between the BFF and the API.

The greater risk around data leaks is fully in the hands of the developer. Simply put, don't send data to the client that it doesn't need to know. 
<br /><br /><br />
[^1] Code420 typically uses JSON Web Tokens. A nice cheat sheet about JWT security can be found here: [Security cheat sheets](https://pragmaticwebsecurity.com/cheatsheets.html)