### Overview
This is where things get interesting, and a bit opinionated.

A common pattern for business logic kind of stuff is to use orchestrators, services, and brokers to segregate responsibilities:
- Brokers: Brokers are a liaison between business logic and the outside world. They are wrappers around external libraries, resources, services, or APIs to satisfy a local interface for the business to interact with them without having to be tightly coupled with any particular resources or external library implementation.[^1]
- Services: Services, in general, are the containers of all the business logic in any given software - they are the core component of any system and the main component that makes one system different from another.[^2]
- Orchestrators: Orchestration services are the combinators between multiple foundation or processing services to perform a complex logical operation. Orchestrator services mainly focus on combining multiple primitive operations or multiple high-order business logic operations to achieve an even higher goal. Orchestrator services are the decision makers within any architecture, the owners of the flow control in any system, and the main component that makes one application or software different from the other.[^3]

Against this backdrop, Orchestrator Components are akin to services. They have the following characteristics:
- They do one thing (render a UI element) and do it well.
- They are agnostic to other UI elements.
- Any service/function they cannot directly handle is deferred to the UI Orchestrator.

The [UI Orchestrator](https://github.com/Code420SW/UIOrchestratorDemo/wiki/UI-Orchestrator) coordinates the interaction of the Orchestrator Components.

### How It Is Used

### Details

### Additional Notes


[^1] [Hassan Habib - The Standard - Brokers](https://github.com/hassanhabib/The-Standard/blob/master/1.%20Brokers/1.%20Brokers.md#10-introduction)<br />
[^2] [Hassan Habib - The Standard - Services](https://github.com/hassanhabib/The-Standard/blob/master/1.%20Brokers/1.%20Brokers.md#10-introduction)<br />
[^3] [Hassan Habib - The Standard - Orchestrators](https://github.com/hassanhabib/The-Standard/blob/master/1.%20Brokers/1.%20Brokers.md#10-introduction)<br />