### Overview
Base components are wrappers around the standard Syncfusion components that are designed to:
- Extend the functionality of the encapsulated component
- Override the standard Syncfusion `e-*` CSS selectors with parameters whose names convey intent
- Provide CSS isolation so that when multiple base components are rendered on the same page, each can be styled independently
- Can be unit tested

Base components do not use any CSS frameworks (e.g., Bootstrap or Tailwind). These are great for masking perceived CSS complexities and providing standardized styling. Instead, the base component uses pure CSS and overrides the Syncfusion `e-*` selectors. The CSS structure of a Syncfusion component is overridden in the base component and the base component's CSS styling parameters are applied where applicable. Moreover, the base component extends CSS selectors to provide CSS isolation so that when multiple base components are rendered on the same page, each can be styled independently.

### How It Is Used
The naming of base components is similar to the corresponding Syncfusion components (e.g., use `ButtonBase` instead of `SfButton`).

The parameters for base components are, to the maximum extent possible, as close as possible to the Syncfusion component. However, a base component exposes more parameters than the Syncfusion component. Every effort has been made to simplify the use of base components by:
- Providing extensive comments at the class level to explain what the component does, required parameters, and, in many cases, best practices
- Providing extensive comments for all parameter
- For CSS-related parameters, provides links to external sources for the underlying CSS type. For instance, the comment for the `IconFontSize` parameter, which maps to a CSS `font-size` parameter, will include a link to how the CSS `font-size` parameter works.
- Default values for most parameters that, to the maximum extent possible, mimic the out-of-the-box settings for the underlying Syncfusion component. If a base component is used with the minimum number of parameters it will render with a similar look and feel as the underlying Syncfusion component.

### Details
When two or more base components are rendered on the same page they can be styled independently or the same. For independent styling, their CSS classes must be isolated. This is achieved through the use of the components' `CssClass` parameters. A "master CSS selector" is created for each component based on the component's `CssClass` parameter. The master selector is then prepended to the standard Syncfusion `e-*` selectors to increase the specificity and, effectively, isolate the application of the CSS styling. If the `CssClass` parameter is left at its default value (typically `string.Empty`) then CSS isolation will not occur.

An example of this concept is as follows (taken from the `ButtonBase` component):
```
    @* To customize the icon for standard buttons *@
    @(masterCssSelector) .e-btn-icon {
        font-size: @IconFontSize;
    }
```
The `masterCssSelector` is defined as `masterCssSelector = ((CssClass == string.Empty) ? "" : $".{ CssClass }.e-btn");`. So, if the `CssClass` parameter is set to "myclass" then the resulting rendered CSS is:
```
    @* To customize the icon for standard buttons *@
    .myclass.e-btn .e-btn-icon {
        font-size: @IconFontSize;
    }
```

Base components expose all event callbacks from the underlying Syncfusion component. These are typically pass-throughs. There are a few cases where the base component will intercept a callback for a particular reason but will defer to the consumer's callback if defined. These are all well documented.

Base components expose a set of public methods the consumer can use to invoke a behavior. The exposed methods typically mimic public methods exposed by the underlying Syncfusion component. Some components expose addition methods. All methods are documented.

### Additional Notes
None at this time.