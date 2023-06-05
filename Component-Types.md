### Overview
The project uses different classes of components ranging from the lowest level (a component from the [Syncfusion](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Syncfusion-Component-Library) library) to the highest level (an Orchestrator Tab). Higher-level components are merely compositions of one or more lower-level components.

In this project, components are reusable artifacts that abstract away underlying complexity. Some components also serve the purpose of standardizing a display element (e.g., an error message or the help system).

The following describes the different classes of components used in the project.

- [Base Components](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Base-Components): Encapsulates a Syncfusion component and provides the ability to extend functionality, override the Syncfusion `e-*` CSS selectors with meaningful parameter names, and can be unit tested.

- [Composite Components](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Composite-Components): A composition of two or more base components to create reusable components.

- [Custom Components](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Custom-Components): These tend to be components based primarily on HTML/CSS. They may accept parameters that govern CSS styling (e.g., element size or color) and typically don't have any code behind them.

- [UI Orchestrator Components](https://github.com/Code420SW/UIOrchestratorDemo/wiki/UI-Orchestrator): These are composite components that are composed to create the UI Orchestrator.

- [Orchestrator Tabs](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Orchestrator-Tabs): These are the functional equivalents to standard Blazor razor pages except they are not directly addressable. They are a composition of lower-level components and, as needed, interact with business objects.




 