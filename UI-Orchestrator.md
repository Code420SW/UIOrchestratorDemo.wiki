### Overview
The `UIOrchestrator` page is the only addressable page in the application. It lives at the `/` URL and is responsible for:
- Setting the page layout
- Injecting the [UI Orchestrator Components](https://github.com/Code420SW/UIOrchestratorDemo/wiki/UI-Orchestrator-Components) and supporting elements into the page layout
- Containerizing the services required by the UI Orchestrator Components
- Handing interactions from/between the UI Orchestrator Components
- Overrides the `:root` HTML element to define the CSS variables from the [Theme Manager](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Theming). These variables are available to all child components for styling.

### How It Is Used
The component is responsible for managing all events from and interactions between child components. It does not contain any business logic. The following summarizes these responsibilities:
   - The component is responsible for creating the layout of the page and populating the child components in the proper HTML elements of the layout.
   - All provided services are initialized when the component is initialized.
   - The component provides a set of public methods (commands) the child components will invoke when an event occurs in a child component (e.g., the user clicks the Sidebar Button to change the opened/closed state of the Sidebar).
   - A series of public methods (queries) are provided so child components can get information about another child component (e.g., the opened/closed state of the Sidebar).
   - A series of private methods that handle certain events (e.g., the user's authentication state has changed, and the user selected a menu item).

### Details

1. Page Layout
   - The `MainLayout` provides the page div for the application and establishes a grid on the page div consisting of three row with one column each.The page div height is set to 100vh meaning it will fill the entire page. The grid rows are defined as `auto, 1fr, auto` meaning the top and bottom rows will be sized based on their contents and the center row will consume the balance of the space.

   - The `UIOrchestrator` component populates the grid rows with its header, main, and footer HTML elements. These elements are containers for other components. The Orchestrator provides basic CSS styling for the HTML elements which should be used to provide basic styling (e.g., height, background, and borders). Note that the child components should provide their own styling.

2. Provided Services
   - [Theme Manager](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Theming): Provides access to the application themes which are injected in the page's HTML `:root` element.
   - [Menu Manager](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Menu-System): Provides access to the security-trimmed menu definitions used by the child menu components.
   - CSS Utilities: A small collection of JavaScript methods.
   - [MediatR](https://github.com/jbogard/MediatR): The well-known library used to support CQRS capabilities

3. Operational Flow
   - Startup: When the component is initially loaded, the Menu Manager and Theme Manager are initialized. After that, the `UserLoginTab` Orchestrator Tab is loaded in the Tab Manager.

   - Operating: The following events are handled by the `UIOrchestrator`:
      - Changing the open/close state of the Sidebar via the Sidebar Button
      - Changes in user authentication state (the `UserLoginTab` authenticates a user's credentials, or the Logout menu item is selected)
      - Switching between light and dark themes
      - Processing a menu item selection

### Additional Notes
There are aspects of the `UIOrchestrator` component in the demo that could be rationalized.

- Use pub/sub messaging instead of public methods (commands)<br />
Since the `UIOrchestrator` is already using MediatR it is fair to consider replacing the public methods (commands) by having the child components publish events about a change in their state and having interested parties subscribe to the events of interest. This would certainly decouple the components. However, given the static nature of the number of child components it seems like overkill. Though, if the UI becomes more dynamic (child components are loaded/unloaded during the application lifecycle), this approach would gain merit.

- Use of MediatR in `UserLogoutHandlerAsync` method<br />
One could argue against the use of the MediatR command request/handler in the `UserLogoutHandlerAsync`. In the demo, the handler simply invokes the [User Credentials](https://github.com/Code420SW/UIOrchestratorDemo/wiki/User-Credentials) `LogoutUser` method which could be invoked directly from the `UserLogoutHandlerAsync` method. However, if additional business logic is required when the user logs out then using MediatR would be the better choice. Up to you.

- Improve handling of routing menu item callbacks<br />
When a menu item is selected the associated callback handler is invoked. All menu items share the component's `MenuItemCallbackHandlerAsync` method which uses a `switch` statement to invoke the callback handler specific to a menu item. This can be improved by building a `Dictionary<string, Action<object>>` which will lookup the correct method to invoke for a particular menu item by its `OrchestratorMenuItem.ItemId`. This would have to exist in the scope of the `UIOrchestrator` since the `Action<object>` methods would also exist in the component.
