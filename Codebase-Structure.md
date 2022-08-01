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

When adding styles, be sure to put them in the correct place. Below is a rough guide for where (and how) to add styles:
- If you're changing up the styles to a Reactstrap component, put them in `theme/custom`. Look for a file in `theme/argon-design-system` that handles a similar section of Reactstrap and edit styles in the same file, but on `theme/custom` (e.g. if you're editing styles for the navigation bar, look for a file in `theme/argon-design-system` that handles the navbar, most likely `navbar.scss`, and edit `theme/custom/navbar.scss`).
- If you're adding styles to a custom component in the `components` folder, you will need to make a file in `modules/` and put styles in there. This is because of NextJS's style importing rules. Once you've added your styles, you will need to follow the guide [here](https://nextjs.org/docs/basic-features/built-in-css-support#adding-component-level-css).
