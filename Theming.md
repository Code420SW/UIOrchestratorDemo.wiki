### Overview
The `ThemeManager` object is a work in progress and is included in the demo "just because". Ignore it if you want since it doesn't contribute to the main purpose of the demo: security.

The demo uses the Syncfusion component library and encapsulates these components in "base" types[^1]. The base types override the Syncfusion CSS classes allowing for CSS isolation and easier custom styling. Custom styles can be defined as CSS variables. This is where the `ThemeManager` comes into play.

The `ThemeManager` is responsible for managing the application theme colors. When instantiated, the application's color pallet is built as well as the definitions for the available themes.

### How It Is Used
The `ThemeManager` defines a standard set of colors (`ThemeManger.colorPalette` dictionary) used by the application which, in the demo, includes standard foreground, background, black, white, and two accent colors. For each color, a range of shades is defined (e.g., fg-100, fg-300, ... fg-900).

Two themes (light and dark) are defined, using the standard colors, that contains the CSS variables used to apply standardized styling to the application. 

### Details

### Additional Notes

<br /><br />
[^1]: See [Component Types](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Component-Types) for details.