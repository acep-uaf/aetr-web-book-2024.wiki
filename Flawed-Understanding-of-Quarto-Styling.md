## Original Goal

We wanted to use styling to customize features in the website and then the web book. Quarto documentation was supposed to tell how to make those changes, but it wasn't always accurate.

## Quarto Documentation

Quarto describes multiple places where configurations can be defined, and then we found a few more:

- Site-wide formats in `_quarto.yml` which holds the [Quarto Project Metadata](https://quarto.org/docs/projects/quarto-projects.html#project-metadata)
  - This includes a `format:html` section where [HTML Options](https://quarto.org/docs/reference/formats/html.html) are defined. These can include a subset of total possible CSS options
- Directory or file headers which are merged with `_quarto.yml` in according to [Metadata Merging Rules](https://quarto.org/docs/projects/quarto-projects.html#metadata-merging)
- [HTML Options](https://quarto.org/docs/reference/formats/html.html#format-options) can specify additional file(s)
  - [CSS Styles](https://quarto.org/docs/output-formats/html-basics.html#css-styles) as additional file(s)
  - A [predefined theme](https://quarto.org/docs/output-formats/html-themes.html) in SCSS
  - Additional [SCSS Styles](https://quarto.org/docs/output-formats/html-themes.html#custom-themes) as additional file(s) listed along with the theme