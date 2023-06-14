Blazor is gaining popularity as a framework to render web applications leveraging the mature C# language and a rich collection of support libraries to enable developers to deliver robust solutions. Like many web applications, Blazor renders single-page applications (SPA) utilizing the @page directives to facilitate navigation and query parameters to pass data between otherwise disparate pages.

This project demonstrates one of the methods Code420 uses to improve security in its Blazor applications. Many elements are included in the demonstration but the primary focus is security.



<br />
<figure>
<img src="https://github.com/Code420SW/UIOrchestratorDemo/assets/97139631/0bbdcd69-6abb-4598-86d7-b2c1f4b35040" width=50% height=50%>
<br />
<figcaption>Source: MS Build 2023, "What's new in .NET 8 for web frontend, backends and futures</figcaption>
</figure
<br />

***

### Demo Application Structure
As mentioned earlier, the demo application uses the Backend for Frontend (BFF) pattern.
- The client (browser) connects to the BFF (Blazor Server)
- The BFF is responsible for UI-related concerns and relies on backend APIs to manage all business aspects of the application
- The API relies on additional external APIs as needed to support the business logic
- Each BFF session (one per client) stores a JSON Web Token (JWT) reflecting an authenticated user's permission.

The security concerns addressed by the demo lie between the client and BFF. It is assumed that since the developer has full control over the deployment of the BFF and API, they can easily harden against security issues. The same cannot be said about the client-BFF relationship: data sent to the client is no longer in the application's control.

Fair warning: Some of the following is opinionated.
