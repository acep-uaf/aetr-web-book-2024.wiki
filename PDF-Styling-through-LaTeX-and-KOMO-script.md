## Original Goal

As requested by Gwen, to make a PDF of AETR that is attractive enough to distribute to legislators.

## Issues that Complicate Achieving This

Each of the issues will be described in the following sections, but here is a rundown

1. Instructing Quarto to render the markdown as PDF
2. Interactive vs Static graphs
3. Styling the result

## Quarto Rendering

[PDF Basics](https://quarto.org/docs/output-formats/pdf-basics.html) covers this pretty well.

* You need to install Tex with `quarto install tinytex`. [PDF Engines](https://quarto.org/docs/output-formats/pdf-engine.html) describes the various distributions and compilation engines that work with Pandoc, but we will stick with the default
* You can manually render with `quarto render --to pdf`
* Automatic rendering is enabled by adding a `pdf:` section to `_quarto.yml`. See the docs for details.
* If you would like a link to the PDF added to the web book, that is `downloads: [pdf]` in `_quarto.yml`. That is in [Customising Book Output](https://quarto.org/docs/books/book-output.html#reader-tools)
