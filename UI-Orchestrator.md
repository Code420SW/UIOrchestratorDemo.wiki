### Overview
The `UIOrchestrator` page is the only addressable page in the application. It lives at the `/` URL and is responsible for:
- Setting the page layout
- Injecting the [UI Orchestrator Components](https://github.com/Code420SW/UIOrchestratorDemo/wiki/UI-Orchestrator-Components) and supporting elements into the page layout
- Containerizing the services required by the UI Orchestrator Components
- Handing interactions from/between the UI Orchestrator Components
- Overrides the `:root` HTML element to define the CSS variables from the [Theme Manager](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Theming). These variables are available to all child components for styling.

### How It Is Used

### Details

1. Overview

2. Page Layout
   - The `MainLayout` provides the page div for the application and establishes a grid on the page div consisting of three row with one column each.The page div height is set to 100vh meaning it will fill the entire page. The grid rows are defined as `auto, 1fr, auto` meaning the top and bottom rows will be sized based on their contents and the center row will consume the balance of the space.

   - The `UIOrchestrator` component populates the grid rows with its header, main, and footer HTML elements. These elements are containers for other components. The Orchestrator provides basic CSS styling for the HTML elements which should be used to provide basic styling (e.g., height, background, and borders). Note that the child components should provide their own styling.

3. Provided Services
   - [Theme Manager](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Theming): Provides access to the application themes which are injected in the page's HTML `:root` element.
   - [Menu Manager](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Menu-System): Provides access to the security-trimmed menu definitions used by the child menu components.
   - CSS Utilities: A small collection of JavaScript methods.
   - [MediatR](https://github.com/jbogard/MediatR): The well-known library used to support CQRS capabilities

4. Operational Flow
   - Startup: When the component is initially loaded, the Menu Manager and Theme Manager are initialized. After that, the `UserLoginTab` Orchestrator Tab is loaded in the Tab Manager.

   - Operating: The following events are handled by the `UIOrchestrator`:
      - Changing the open/close state of the Sidebar via the Sidebar Button
      - Changes in user authentication state (the `UserLoginTab` authenticates a user's credentials, or the Logout menu item is selected)
      - Switching between light and dark themes
      - Processing a menu item selection

### Additional Notes
Use pub/sub