This project uses the [Syncfusion](https://www.syncfusion.com/blazor-components) component library. Why Syncfusion? Good capabilities, great support, and a [generous community license policy](https://www.syncfusion.com/products/communitylicense).

_**Recent versions of the Syncfusion library require a license key. They offer trial licenses and, for qualified organizations, the community license (linked above). You will need a license key to run the demo.**_

One of the downsides of using a component library is that you remain entangled with having to learn HTML and CSS to
a greater degree than other Blazor component libraries that are more framework-based (they hide these complexities to the maximum
extent possible). Authors wanting to tailor application styling are tasked with a certain degree of HTML and CSS mastery.
Generalized component libraries don't always lend themselves to extensibility and testability.

Syncfusion is no different. Their components provide default styling (the demo uses Bootstrap) through their `e-*` CSS classes. The real challenge is puzzling through the HTML structure of the components to effect custom styling requirements. And then remembering the structures every time a component is used.

All of the base components provide comprehensive (perhaps, not total) styling options through a set of meaningful parameters. They use the Convention Over Configuration paradigm by providing default parameter values that mimic the Syncfusion out-of-the-box behavior. The base components also provide CSS isolation so multiple components on a page can be independently styled.

All parameters are annotated and include links to external sources to guide usage (I never remember the structure of the CSS linear-gradient function). Base components also expose the methods from the Syncfusion components, and in some cases, extend them. Finally, base components are testable entities.



