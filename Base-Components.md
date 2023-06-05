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
- Default values for most parameters that, to the maximum extent possible, mimic the out-of-the-box settings for the underlying Syncfusion component. If a base component is used with the minimum number of parameters it will render with the same look and feel as the underlying Syncfusion component.

### Details

### Additional Notes