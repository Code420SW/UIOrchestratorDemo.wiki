### Overview
Composite components consist of two or more base and/or custom components. The composite component is a reusable component that simplifies the repeated deployment of a more complex object (component and additional code-behind).

### How It Is Used
There are no rules about composite components. They are what you want them to be. An explanation of the three composite components in the demo will illustrate how Code420 utilizes them.

#### HelpButton Component
The `HelpButton` component is composed of the `ButtonBase` and `ToolTipBase` components and renders a circular button with a question mark icon and no text. The component is typically used adjacent to a UI element for which the user may desire additional information. The styling uses standard styling (from the [Theme Manager](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Theming)).

Three parameters are exposed related to the child `ButtonBase` component that set the margin, padding, and disabled state of the button.

Three parameters are exposed related to the child `ToolTipBase` component that set the tooltip's height, width, and content. The tooltip is rendered centered below the help button after the user hovers over the help button for half a second.

The `CssClass` parameter ties the `ButtonBase` and `ToolTipBase` components together. It is used to set the CSS class for the button and designate it as the tooltip's target.

<br />
#### HelpDialog Component

<br />
#### UserLoginEmailHelp Component

<br />
### Details
Composite components are what you want them to be. At Code420 we follow some simple guidelines:
- A composite component exposes very few parameters. We do not replicate the parameters or methods exposed by the child components. Just the ones that are meaningful to the use of the composite component.

### Additional Notes
None at this time.