### Overview
This is where things get interesting, and a bit opinionated.

A common pattern for business logic kind of stuff is to use orchestrators, services, and brokers to segregate responsibilities:
- Brokers are a liaison between business logic and the outside world. They are wrappers around external libraries, resources, services, or APIs to satisfy a local interface for the business to interact with them without having to be tightly coupled with any particular resources or external library implementation.[^1]
- Services, in general, are the containers of all the business logic in any given software - they are the core component of any system and the main component that makes one system different from another.[^2]
- Orchestration services are the combinators between multiple foundation or processing services to perform a complex logical operation. Orchestrator services mainly focus on combining multiple primitive operations or multiple high-order business logic operations to achieve an even higher goal. Orchestrator services are the decision makers within any architecture, the owners of the flow control in any system, and the main component that makes one application or software different from the other.[^3]

Against this backdrop, Orchestrator Components are akin to services. They have the following characteristics:
- They do one thing (render a UI element) and do it well.
- They are agnostic to other UI elements.
- Any service/function they cannot directly handle is deferred to the UI Orchestrator.

The [UI Orchestrator](https://github.com/Code420SW/UIOrchestratorDemo/wiki/UI-Orchestrator) coordinates the interaction of the Orchestrator Components.

### How It Is Used
The demo deploys the following Orchestrator Components:
- Menu: Responsible for rendering a vertical menu within the Sidebar element. The menu structure is a collection of `OrchestratorMenuItem` objects. The collection is exposed by the UI Orchestrator and referenced via the `OrchestratorRef` parameter. 
- Horizontal Menu: Responsible for rendering a horizontal menu within one of the header elements. The menu structure is a collection of `OrchestratorMenuItem` objects. The collection is exposed by the UI Orchestrator and referenced via the `OrchestratorRef` parameter.
- Sidebar: Responsible for rendering a collapsible sidebar element on the left side of the application page. It containerizes the Menu element.
- Sidebar Button: Responsible for rendering a button in one of the header elements. When the button is clicked, the open/closed state of the Sidebar element is changed.
- Tab Manager: Responsible for containerizing all [Orchestrator Tabs](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Orchestrator-Tabs) which render the business elements of the application.

### Details
The [UI Orchestrator](https://github.com/Code420SW/UIOrchestratorDemo/wiki/UI-Orchestrator) composes the UI Orchestrator Components in the `UIOrchestrator` page. All components directly receive a reference to the `UIOrchestrator` through a parameter. The exception is the `TabManager` who receives the reference through a CascadingParameter (so that all child elements receive the reference too).

As events occur in a UI Orchestrator Component, a method in the UI Orchestrator is invoked. The UI Orchestrator, in turn, may invoke a public method in one of the components in response to the event. It should be noted that the components handle a very small number of events. Likewise, they expose very few public methods.

### Additional Notes
There is a tight coupling between the UI Orchestrator and the UI Orchestrator Components. Not always a best practice, but in this application, it can be justified to reduce complexity. It can be argued that the interactions between UI Orchestrator Components can/should use a pub/sub pattern versus calls into/from the UI Orchestrator. This is certainly an option. We opted against this approach due to the added complexity that doesn't add value. Since the UI elements are static, the published events and event subscribers are also static throughout the life of the application. If the UI elements were more dynamic, pub/sub may be a better approach.


[^1] [Hassan Habib - The Standard - Brokers](https://github.com/hassanhabib/The-Standard/blob/master/1.%20Brokers/1.%20Brokers.md#10-introduction)<br />
[^2] [Hassan Habib - The Standard - Services](https://github.com/hassanhabib/The-Standard/blob/master/1.%20Brokers/1.%20Brokers.md#10-introduction)<br />
[^3] [Hassan Habib - The Standard - Orchestrators](https://github.com/hassanhabib/The-Standard/blob/master/1.%20Brokers/1.%20Brokers.md#10-introduction)<br />