### Overview
The [Security Considerations](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Security-Considerations) section mentioned that one of the IDOR vulnerabilities in a web app is the modification of query parameters in the URL. In the demo the [UI Orchestrator](https://github.com/Code420SW/UIOrchestratorDemo/wiki/UI-Orchestrator) is the mechanism to mitigate this vulnerability. The UI Orchestrator is the only page with a `@page` directive and, therefore, is the only addressable URL in the app. But this only renders the base user interface.

The Orchestrator Tabs compose the meat of the application. They are just like any other page except they lack the `@page` directive for addressability. Instead, they are addressed through the [Menu System](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Menu-System), and since the menus are security-trimmed against the user permissions, access to the Orchestrator Tabs is security-trimmed.

### How It Is Used
Orchestrator Tabs are similar to standard razor pages. 

They ARE/DO:
- Stand-alone razor pages
- Encapsulate HTML, CSS, and child components
- Utilize `@code` directives or support code-behind
- Encapsulate all child functions (e.g., if the tab is a list of all customers with the option to edit one, the tab will use a child component--perhaps a dialog box--for editing).

They ARE NOT/DO NOT:
- Use `@page` directives for addressability
- Use `NavigationManager` to navigate to another Orchestrator Tab

Orchestrator Tab in the demo MUST:
- Accept an `OrchestratorRef` parameter which is cascaded from the parent `UIOrchestratorTabManager`.
- Accept the `MenuItemId` parameter which is injected in the RenderFragment that defines the Orchestrator Tab (see below).

### Details
Orchestrator Tabs are what you want them to be as long as the guidelines above are met. Making them available for use is straightforward. The following describes the process:
- The menu system starts with a collection of `MenuItemDefinitionDto` objects. The object's `MenuItemComponentName` property contains the path to the associated Orchestrator Tab. This path is relative to the base path defined in `UIOrchestratorConstants.OrchestratorTabBaseNamespace`.
- The `MenuManager` converts the collection of `MenuItemDefinitionDto` objects into a collection of `OrchestratorMenuItem` objects which contain a `TabDefinition` object.
- The `TabDefinition` object has a `ContentTemplate` parameter which is a RenderFragment containing the full definition of the Orchestrator Tab.
- The RenderFragment is constructed in the `MenuManager.BuildRawMenu` method which concatonates the base and relative paths to get a full reference to the Orchestrator Tab. The reference is used, along with the `MenuItemDefinitionDto.MenuItemId`, to build the RenderFragment (see `MenuManager.RenderComponent` method) which injects the `MenuItemDefinitionDto.MenuItemId` as the `MenuItemId` parameter for the Orchestrator Tab.

At this point, the menu system contains a fully defined Orchestrator Tab RenderFragment which, when the menu item is selected, will cause the tab to be rendered in the Tab Manager. Note that a menu item may not contain an Orchestrator Tab. This is discussed further [UI Orchestrator](https://github.com/Code420SW/UIOrchestratorDemo/wiki/UI-Orchestrator) section.

### Additional Notes
The demo contains four Orchestrator Tabs each demonstrating some basic concepts:
- `UserLoginTab`: A functional page that acquires user credentials and authenticates the user.
- `DummyTab`: A do-nothing page that renders simple HTML and contains no code (other than the requisite `MenuItemId` parameter which is not used).
- `FavoritesMenuTab`: Demonstrates a more complicated HTML/CSS application. It renders the menu system as a "favorites" menu. The only code-behind handles menu selection events.
- `ConfigurationTab`: Demonstrates the use of an Orchestrator Tab encapsulating additional tabs by rendering a child Tab Manager. There may be cases where an Orchestrator Tab has "sub-pages" and, since an Orchestrator Tab must be a stand-alone entity, this is one method for handling sub-pages. It should be noted that there are other techniques for handling sub-pages. For instance a multi-part wizard-like element. This concept is not included in the demo but can be added if there is any interest. One other aspect of the `ConfigurationTab` is its use of CSS isolation for styling.