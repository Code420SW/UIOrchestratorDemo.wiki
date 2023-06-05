### Overview
The `ThemeManager` object is a work in progress and is included in the demo "just because". Ignore it if you want since it doesn't contribute to the main purpose of the demo: security.

The demo uses the Syncfusion component library and encapsulates these components in "base" types[^1]. The base types override the Syncfusion CSS classes allowing for CSS isolation and easier custom styling. Custom styles can be defined as CSS variables. This is where the `ThemeManager` comes into play.

The `ThemeManager` is responsible for managing the application theme colors. When instantiated, the application's color palette is built as well as the definitions for the available themes.

### How It Is Used
The `ThemeManager` defines a standard set of colors (`ThemeManger.colorPalette` dictionary) used by the application which, in the demo, includes standard foreground, background, black, white, and two accent colors. For each color, a range of shades is defined (e.g., fg-100, fg-300, ... fg-900).

Two themes (light and dark) are defined, using the standard colors, that contains the CSS variables used to apply standardized styling to the application. The `UIOrchestrator` Razor page injects the CSS variables into the root element[^2] so they are available to all child elements.

When the user changes themes, the CSS variables are updated in `UIOrchestrator` and are cascaded down to all child components.

### Details
Each theme is a dictionary containing standardized keys. The value associated with a key varies by theme but is an element in the standard color palette. Keys follow the BEM naming convention (see Additional Notes below). 

The themes define CSS variables that standardize the application's color scheme. The variables are injected in the root element of `UIOrchestrator` and are available to all child elements.

Child elements (components) use the CSS variables to apply component styling. For example (taken from `UIOrchestratr.razor`):
```
    @* Set styling for the main element *@
    .page__main {
        background-color: var(--tab__container--bg);
        color: var(--tab__container--fg);
        overflow-y: auto;
    }
```

A theme dictionary contains a key called `tab__container--bg`. This value is injected into the root element using `--tab__container--bg: @themeManager.GetThemeItem("tab__container--bg");` and is available to all child components.

### Additional Notes
The intent is to use the BEM ([Block Element Modifier](https://css-tricks.com/bem-101/)) naming convention for the CSS variables defined in the themes. The application of this naming style is imperfect. Apologies in advance for the inconsistencies; this is a work on progress.

<br /><br />
[^1]: See [Component Types](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Component-Types) for details.

[^2]: One aspect of the demo is to demonstrate how to implement a single-URL application. The `UIOrchestrator` lives at the single-URL and containerizes all components.