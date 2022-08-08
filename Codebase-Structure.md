## Overview

This website follows the typical layout for a NextJS project, with a few custom additions due to translating over the [Argon Design System](https://www.creative-tim.com/product/argon-design-system-react) from React, and the needs of our specific website.

## Folders

Below is a list of all folders in the project and what they're responsible for:

| Folder name  | Description |
|--------------|-------------|
| `.github`    | Contains code for automatic deployment (i.e. whenever we push to `main`, that code gets automatically put onto [coopsoc.com.au](https://coopsoc.com.au)). |
| `components` | Contains all React components that aren't full pages. |
| `data`       | Contains any repeatable data that shouldn't be hardcoded (e.g. a list of all Charity events, or the names/descriptions of the Co-op Soc team). |
| `pages`      | Contains all webpages to be displayed, see below for more details. |
| `public`     | Contains all images, icons, PDFs, and other assets. |
| `styles`     | Contains all styles, including the Argon template. |

`pages` is a special folder in NextJS projects - all `.jsx` files are automatically "mapped" to a corresponding web address (except `_app.jsx` and `_document.jsx`, which are special NextJS files). Below are some examples of mappings between files in `pages` and their corresponding webpage locations:

| File name              | Web address                             |
|------------------------|-----------------------------------------|
| `pages/team`           | `https://coopsoc.com.au/team`           |
| `pages/podcast`        | `https://coopsoc.com.au/podcast`        |
| `pages/blog/placement` | `https://coopsoc.com.au/blog/placement` |

This feature of NextJS makes it really easy for us to add new pages/folders and move them around - this would have been much harder in a vanilla React app.

## Styling

Because the template we're using, Argon, uses SCSS under the hood, we're using SCSS in this project as well. A good thing about SCSS is that it is basically like vanilla CSS, but with a couple of extra features thrown in to make life easier (such as variables, loops, and the ability to import files). For a more detailed look at SCSS and its features, go [here](https://sass-lang.com/guide).

Inside the `styles` folder is both style code for the Argon template and our custom code:

| File/folder name             | Description |
|------------------------------|-------------|
| `globals.scss`               | Styles for *every* webpage. This is usually reserved for styles that determine the general layout of the website (e.g. locking the footer to the bottom of the page). |
| `modules/`                   | Styles for individual webpages/components, see below for more details. |
| `theme/argon-design-system/` | **Do NOT edit files here.** Styles from the Argon template. |
| `theme/react/`               | **Do NOT edit files here.** Styles to get certain React libraries to play nice with Argon. |
| `theme/main.scss`            | **Do NOT edit this.** File that makes sure our custom styles play nice with Argon. |
| `theme/custom/`              | All our custom overrides for Argon (e.g. our custom pastel colour scheme). |

When adding your own styles, it might be a bit daunting as to where everything goes. TL;DR:

> If you need to style a component that *you* made (and it's not reused often), **put it in `modules/`**. If you need to style a component that *someone else* made, **put it in `theme/custom`.

### Styles in the `modules` folder

Let's say you have a custom class within a page or a smaller component:

```jsx
// components/Foo.jsx
const Foo = () => {
  return (
    <>
      <p className="foo-paragraph">Hello!</p>
      <p className="foo-paragraph">Goodbye.</p>
    </>
  );
};

export default Foo;
```

We want to add some custom styles to the `foo-paragraph` class. To do this, we would need to create a file in the `modules` folder, called `{filename}.module.scss`. In our case, we would call the folder `Foo.module.scss`.

> We need to include the `.module` here because NextJS does not support us importing arbitrary CSS files from JavaScript, only things that are known as "CSS modules" - see [here](https://nextjs.org/docs/basic-features/built-in-css-support#adding-component-level-css) for more details.

```scss
// styles/modules/Foo.module.scss
.foo-paragraph {
  color: green;
}
```

We will then need to import this CSS module into our JSX file:

```jsx
import styles from "styles/modules/Foo.module.scss";
```

Furthermore, we need to change the `className` property of our `p`s, because CSS modules mangle our class names. This is actually a really good feature, since it means that two CSS module files that have styles for the same name can be used individually - if we have some other module `Bar.module.scss` with a style for `.foo-paragraph`, these styles won't clash with the ones in `Foo.module.scss`.

```jsx
<p className={styles["foo-paragraph"]}>Hello!</p>
```

Congratulations! You've just added custom styles using CSS modules.

### Styles in the `theme/custom` folder

Let's use the example of the coloured buttons on the [main page for the website](https://coopsoc.com.au/). If we look in `theme/argon-design-system`, these themes are defined in the `buttons.scss` file, so we'll make our own `buttons.scss` file with our custom styles that'll override whatever's in Argon.

This is the code for `theme/custom/buttons.scss`:

```scss
.btn-icon {
    @each $color, $value in $icon-colors {
        $hover-value: map-get($icon-hover-colors, $color);

        &.btn-icon-#{$color} {
            color: $value;
            background-color: $hover-value;
            border-color: $hover-value;

            &:hover {
                color: $hover-value;
                background-color: $value;
                border-color: $value;
            }
        }
    }
}
```

You can see that there's a little bit of custom syntax here - `@each` is SCSS's version of a for loop. We also have a couple of variables, `$icon-colors` and `$icon-hover-colors`, that are used in this for loop to create custom colours for `.btn-icon-style1`, `.btn-icon-style2` and `.btn-icon-style3`.

These variables are defined in `theme/custom/variables.scss`, and if you need to make any extra variables that are on-theme (or you want to use an existing variable), they can all be found in this file:

```scss
$icon-colors: (
    "style1": #e095bb,
    "style2": #788fd3,
    "style3": #7ad4fa,
);

$icon-hover-colors: (
    "style1": #fdedea,
    "style2": #dee3f3,
    "style3": #e2f5fd,
);
```

The above is SCSS's syntax for maps, where a string is mapped to an RGB value.

Once we're done implementing our own styles and adding variables, if we've made a new file, we will need to import it in our `theme.scss` file, found in `theme/custom/theme.scss`:

```scss
@import "vendor/nouislider.scss";

// Where our styles go
@import "buttons";
@import "icons";
@import "navbar";
@import "section";
```

Congratulations! You've just added styles to our custom theme.