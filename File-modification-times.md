## Original Goal

To have a date at the top of every page that reflects when that individual page was modified - not when it was rendered. It is easy in Quarto to add a date, but every way that was tried has the same date on every page.
- [Date Formatting](https://quarto.org/docs/reference/dates.html)
- In the [Title Block](https://quarto.org/docs/authoring/title-blocks.html)
- On [HTML Pages](https://quarto.org/docs/reference/formats/html.html#title-author) i.e. in `_quarto.yml`

## Different Dates Locally

This is possible.  You can include R code that refers to any file in the repo and it will return the modification time for that specific file.  So something like this will give 2 dates (albeit with a crazy decimal number for seconds)

```
---
title: "Data Portal"
subtitle: "Download the Data Used in the Report's Figures"
date-format: "MMM D, YYYY [at] HH:mm z"
params:
  qmd_file: "data.qmd"
  db_file: "data/working/aetr.db"
...

\```{r, echo=FALSE,warning=FALSE,message=FALSE}
\```
This page last modified: `r file.info(params$qmd_file)$mtime`

Database file last modified: `r file.info(params$db_file)$mtime`
```

## Git's disregard for modification times

The GitHub actions part of the repo (the workflow) changes the modification time of the file. "Git stores the last modification time for each file, based on its commit history" not the local modification time. That means when the workflow checks out the repository, it uses that time as the file modification time, which throws off Quarto's render. For git, this is a feature not a bug. This is so that any source code builds with `make` will be triggered for all the files. There are lots of work-around to be found by googling but they rely on other packages or are platform specific.  

More notes
- [Ur StackOverflow](https://stackoverflow.com/questions/1964470/whats-the-equivalent-of-subversions-use-commit-times-for-git)
- An old [git wiki](https://archive.kernel.org/oldwiki/git.wiki.kernel.org/index.php/GitFaq.html#Why_isn.27t_Git_preserving_modification_time_on_files.3F) describing modification times. 

## Possible Solutions

This has been noted in the context of Quarto. For instance [this fix](https://github.com/adityam/stochastic-control/tree/quarto/.github/scripts) was offered in response to [this issue](https://github.com/quarto-dev/quarto-cli/discussions/5899#discussioncomment-7673260).  However, that fix didn't work in our context. It bombs completely in MacOS with because MacOS doesn't like the argument to `date`. In the repo, it changed the file modification time to the commit time, but that time is _still_ the same for all the files.

Here is a [pre-commit hook](https://toroid.org/git-last-modified) that changes an HTML tag in the code with a `sed` command. And here is [another pre-commit hook](https://mademistakes.com/notes/adding-last-modified-timestamps-with-git/) that does the same to a markdown file in the context of `Jekyll`. The latter seems like it would work pretty well.

[Adding last modified timestamps to content](https://idratherbewriting.com/blog/adding-last-modified-timestamps-to-documentation/) describes the problem in the context of blog pages. He ended up hard-coding it. His reasoning is that "What readers expect when viewing the last-modified tag is the date when the content was last edited in some marginally significant way." so he didn't want it triggered for minor changes like typo fixes.

