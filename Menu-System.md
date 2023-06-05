### Overview
The `MenuManager` object is responsible for maintaining the state of the menu system and is the primary access control system. The object is registered in DI as a scoped service (basically, a singleton for each client connection) and injected in the UIOrchestrator.

The menu system is treated as a business object. It is stored in a repository and retrieved using the backend API. In its raw form, the system is defined as a flat hierarchy in which each menu item contains the following properties (see `MenuItemDefinitionDto`):
- A unique ID
- A reference to its parent ID (if any)
- Its scope (which menu it will be displayed in)
- The permission required to access the menu item
- The relative path to the Blazor Server component rendered (if any) when the menu item is selected
- Additional styling parameters

### How It Is Used
The Blazor Server uses the Syncfusion Menu component to display menu items and the Tab Manager component to encapsulate the user interface elements. Therefore, the list of `MenuItemDefinitionDto` objects is converted to a list of `OrchestratorMenuItem` objects which extends the properties of the `MenuItemDefinitionDto` object so they are easily fed to the Menu and Tab Manager components. More on this in later sections.

### Details
The `UIOrchestrator` component initializes the menu system (see `MenuManager.InitializeMenusAsync` method) which executes the following actions:
- Load the list of `MenuItemDefinitionDto` from the backend API (see `LoadMenuItemDefinitionsAsync`). Note that for the demo the `MenuItemDefinitionDto` objects are statically defined in the `MenuItemDefinitionsQueryHandler`.
- Convert the `MenuItemDefinitionDto` objects to `OrchestratorMenuItem` objects (see `BuildRawMenu`).
- Security-trim the menu items (see `ApplyPermissionsToRawMenu`). This is where the user's permissions are compared to the permissions required for menu items. If a user does not have sufficient permissions, the `OrchestratorMenuItem.IsHidden` property is set to true. Also worth noting is that the Login and Logout menu items are trimmed as appropriate for the user's authentication state (don't show the Login menu item for an authenticated user).
- Convert the flat menus into hierarchical menus (see `BuildMenuHierarchy`). This is invoked to build the Sidebar and HorizontalMenu objects. The menu items selected into these objects are determined by the state of the `OrchestratorMenuItem.MenuItemScope` (which menu an items is displayed in) and `OrchestratorMenuItem.IsHidden` (is the user allowed to access the menu item) properties.

### Additional Notes
#### Callback Handler
The `MenuManager` has a callback handler (`Action<object> menuItemCallbackHandler`) which is injected into each `OrchestratorMenuItem.MenuItemCallback` property. The consumer of the `MenuManager` must use the `RegisterMenuItemCallbackHandler` method to register the method used to process a menu item selection event (the `UIOrchestrator` registers its `MenuItemCallbackHandlerAsync` method). 

When a menu item is selected the `UIOrchestrator.MenuItemCallbackHandlerAsync` is invoked. The Syncfusion Menu component's `ItemSelectedHandler` event callback handler will invoke this method

#### Helper Methods
The `MenuManager` provides a series of helper methods (e.g., `GetMenuItemTextFromMenuItemId` and `GetTabDefinitionFromMenuItemId`).