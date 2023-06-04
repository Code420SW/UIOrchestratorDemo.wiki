The primary focus of the project is to demonstrate a method we use to minimize security risks in a Blazor app. To demonstrate the method, this section will address:
- Authentication: Who is the user?
- Authorization: What is the user allowed to do/access?
- User Credentials: Maintains the user's current authentication and authorization state.
- Menu System: Controls what the user can access.
- Theming: Not relevant to security; a tag-along artifact.
- UI Orchestrator: Provides a single-URL interface.

What is not included in the demo is the backend code. Our architecture uses MediatR command/query handlers for business logic. Handlers are responsible for pre-processing requests (e.g., validation), invoking orchestrators[^1], and post-processing responses (e.g., logging, mapping to DTO). The use of orchestrators is omitted from the demo and the response is mocked by the handlers. The omitted backend elements are discussed in subsequent sections,

[^1]: The orchestrator is part of the orchestrator/service/broker pattern. Brokers are ports to external systems (e.g., DB, API). Services are small modules that do one thing really well and will invoke brokers--typically, just one--as needed to accomplish that task. Orchestrators invoke one or more services to complete complex tasks.