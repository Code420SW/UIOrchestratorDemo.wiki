There are many authentication providers available to developers ranging from the .NET Identity to full Active Directory style (e.g., AzureAD). The specific authentication provider is not important to this demo.

Code420 apps use an authentication provider that issues a JSON Web Token (JWT) when a user is authenticated. The JWT is valid for a short period of time and 