There are many authentication providers available to developers ranging from the .NET Identity to full Active Directory style (e.g., AzureAD). The specific authentication provider is not important to this demo.

Code420 apps use an authentication provider that issues a JSON Web Token (JWT) when a user is authenticated. The JWT is valid for a short period of time and is issued a refresh token[^1]. The token is issued by the backend API and stored in Blazor Server (in the `UserCredentials` object). The JWT is not sent to the client browser since the Blazor Server SignalR channel isolated clients.

The JWT contains two claims (other than the standard JWT claims). One contains a GUID representing the user ID. The second contains the permissions assigned to the user in an encoded format. (The permissions are present in the JWT so that the API endpoints can validate access control.) These claims are immutable without invalidating the JWT[^2] meaning that even if the JWT is intercepted, it cannot be altered.

Key Security Mitigations:
- The authentication API endpoint is accessed only by Blazor Server so that the ability to intercept the JWT is limited.
- The JWT contains minimal human-readable data; even if hackers managed to intercept it, little useable data is exposed.
- The immutability property of the JWT prevents alteration.

Open Security Issues:
- The "login" API endpoint must be available to unauthenticated users. Therefore, it is important to ensure this endpoint is not discoverable and the underlying authentication system provides sufficient restriction to prevent credential discovery.

<br /><br />
[^1]: The refresh token is used by the Blazor Server orchestrators. If access to a backend API endpoint is denied due to an expired JWT, the error is reported back to the orchestrator and its will automatically attempt to refresh the JWT and reprocess the original request.

[^2]: Just to state the obvious: The JWT signing key must be secure to prevent discovery.