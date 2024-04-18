## What we wanted

Dayne asked for a "How to Cite" statement on the Credits page. This got expanded to download buttons that can export various bibliographic formats.

## Background

Quarto can incorporate citations using PanDoc in various formats ([Citations and Footnotes](https://quarto.org/docs/authoring/footnotes-and-citations.html)).  They document the formats thusly
- BibLaTeX (`.bib`) file
- BibTeX (`.bibtex`) file
- CSL ([Citation Style Language](https://citationstyles.org/)) file which specifies the formatting to use when generating the citations and bibliography
  - alternatively could use natbib or biblatex to generate the bibliography (out of scope)

[BibLaTeX](https://ctan.org/pkg/biblatex?lang=en) is a package to format bibliographies in LaTex. BibLATEX has a backend program, [“biber”](https://ctan.org/pkg/biber), that it uses to read and process the bibliographic data. [BibTeX](https://www.bibtex.org) was introduced 25 years ago to do the same. [Overleaf's opinion on BibTeX](https://www.overleaf.com/learn/latex/Bibliography_management_with_bibtex) is that:

> If you are starting from scratch we recommend using [biblatex](https://www.overleaf.com/learn/latex/Bibliography_management_in_LaTeX) because that package provides localization in several languages, it’s actively developed and makes bibliography management easier and more flexible.

