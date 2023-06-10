### Overview
Composite components consist of two or more base and/or custom components. The composite component is a reusable component that simplifies the repeated deployment of a more complex object (component and additional code behind).

### How It Is Used
There are no rules about composite components. They are what you want them to be. An explanation of the three composite components in the demo will illustrate how Code420 utilizes them.

#### HelpButton Component
The `HelpButton` component is composed of the `ButtonBase` and `ToolTipBase` components and renders a circular button with a question mark icon and no text. The component is typically rendered adjacent to a UI element for which the user may desire additional information. Standard styling is used (from the [Theme Manager](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Theming)).

See the `UserLogin` Orchestrator Tab component which renders the `HelpButton` component adjacent to the password textbox using the following code:
```
   <HelpButton @ref=passwordHelpButton
               CssClass="user-login-password-help"
               ButtonMargin="2.5em 0 0 1em"
               TooltipHeight="auto"
               TooltipWidth="250px">
            
            <TooltipContent>
                ... content omitted for brevity in this snippet ...
            </TooltipContent>
    </HelpButton>
```

Three parameters are exposed related to the child `ButtonBase` component that set the margin, padding, and disabled state of the button.

Three parameters related to the child `ToolTipBase` component that set the tooltip's height, width, and content are exposed. The tooltip is rendered below the help button after the user hovers over the help button for half a second.

The `CssClass` parameter ties the `ButtonBase` and `ToolTipBase` components together. It is used to set the CSS class for the button and designate it as the tooltip's target.


#### HelpDialog Component
The `HelpDialog` component is composed of a single `DialogBoxBase` component used to render a dialog box displaying extended help information. An example of its usage is described below.

This is considered a composite component because it standardizes the structure of the CSS classes used in the dialog's content that applies consistent styling to all help dialogs in the application. 

Five parameters are exposed which control the dialog's parent element, the content of the header, body, and footer section, and a suffix that is appended to the CSS selectors to provide isolation.

Otherwise, this is a simple component.

#### UserLoginEmailHelp Component
The `UserLoginEmailHelp` component is composed of the `HelpButton` and `HelpDialog` components.

See the `UserLogin` Orchestrator Tab component which renders the `UserLoginEmailHelp` component adjacent to the email textbox using the following code:
```
   <UserLoginEmailHelp @ref=emailHelpComponent
                       Target=".page__main"
                       CssClassSuffix="user-login-email-help"
    />
```

The component is rendered on the `UserLogin` Orchestrator Tab adjacent to the Email textbox. The `HelpButton` is rendered and, when hovered, a tooltip is displayed. The tooltip contains a "Learn More" button that, when clicked, renders the `HelpDialog`.

The important thing to note is the use of the `CssClassSuffix` parameter passed to the `UserLoginEmailHelp` component. The string value is used as a suffix to the standardized CSS class prefixes used in the `ContentFragment` RenderFragment parameter of the `HelpDialog` definition within the `UserLoginEmailHelp` component (HTML sections collapsed for brevity):

```
   div class=@($"content__{ CssClassSuffix }")>
      <article class=@($"card__{ CssClassSuffix }")>
      </article>
      <article class=@($"card__{ CssClassSuffix }")>
      </article>
      <article class=@($"card__{ CssClassSuffix }")>
         <article class=@($"card-section__{ CssClassSuffix }")>
         </article>
         <article class=@($"card-section__{ CssClassSuffix }")>
         </article>
         <article class=@($"card-section__{ CssClassSuffix }")>
         </article>
      </article>
   </div>
```

These CSS root class names are used in the `<style />` section of the `HelpDialog` component:

```
    @($".card__{ CssClassSuffix }") {
        padding: 0.75em 1em;
        background-color: var(--dialog-help__background-color);
    }

    @($".card-section__{ CssClassSuffix }") {
        padding: 0 1em 0.75em 1em;
        background-color: var(--dialog-help__background-color);
    }
```

### Details
Composite components are what you want them to be. At Code420 we follow some simple guidelines:
- A composite component exposes very few parameters. We do not replicate the parameters or methods exposed by the child components. Just the ones that are meaningful to the use of the composite component.

### Additional Notes
None at this time.