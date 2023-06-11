### Overview
The [Security Considerations](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Security-Considerations) section mentioned that one of the IDOR vulnerabilities in a web app is the modification of query parameters in the URL. In the demo the [UI Orchestrator](https://github.com/Code420SW/UIOrchestratorDemo/wiki/UI-Orchestrator) is the mechanism to mitigate this vulnerability. The UI Orchestrator is the only page with a `@page` directive and, therefore, is the only addressable URL in the app. But this only renders the base user interface.

The Orchestrator Tabs compose the meat of the application. They are just like any other page except they lack the `@page` directive for addressability. Instead, they are addressed through the [Menu System](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Menu-System), and since the menus are security-trimmed against the user permissions, access to the Orchestrator Tabs is security-trimmed.

### How It Is Used

### Details

### Additional Notes