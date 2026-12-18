
<!-- README.md is generated from README.Rmd. Please edit that file -->

# AAGI shared code database

## Motivation

This project was motivated by our team’s desire to:

- Reduce duplication in our coding practices
- Offer shared resources to support growing AAGI community, especially
  newcomers
- Improve statistical rigour and coding practices
- Create opportunities to connect and collaborate
- Identify areas of greatest code duplication/overlap for creating
  software

## Contents

In this repository, you will find the code that:

- Compiles the metadata of shared [desk-drawer
  code](https://aagi-aus.github.io/AAGIverse-shared-code/database/#what-is-desk-drawer-code)
  into a [searchable
  database](https://aagi-aus.github.io/AAGIverse-shared-code/database/dtable.html)
- Provides
  [guidance](https://aagi-aus.github.io/AAGIverse-shared-code/database/usage.html)
  on how to interact and contribute to the database

## Dependencies

This project is built using Quarto and dependencies are managed using
[`renv`](https://rstudio.github.io/renv/)

To get started:

1.  Clone this repository locally to your computer
2.  Open it in RStudio or your chosen IDE
3.  Install `renv`

``` r
install.packages("renv")
```

4.  Restore the R environment. This will take a while and install all
    the required dependencies needed to render the entire website.

``` r
renv::restore()
```

5.  Rebuild the entries and pull the latest package metrics. The
    metrics in `data/processed/` are only as fresh as the last commit;
    the live site refreshes them daily. Submissions come in through
    Microsoft Forms and arrive as a pull request that adds them to
    `data/submissions/entries.csv`, see [data/README.md](data/README.md).

``` bash
Rscript scripts/refresh_data.R
```

6.  Click on any .qmd and hit ‘Render’ or use the `quarto render` and
    `quarto preview` command on the command line

## Project Team

This project would not be possible without the support and efforts of
[our
team](https://aagi-aus.github.io/AAGIverse-shared-code/database/#our-team).

## Reach out

We are always open to feedback and welcome new ideas. Please submit a
[GitHub Issue](https://github.com/AAGI-AUS/AAGIverse-shared-code/issues),
email <aagi@uq.edu.au>, or see the [Contact
section](https://aagi-aus.github.io/AAGIverse-shared-code/database/#contact)
of the website.

## Licence

The code in this repository is licensed under the [GNU General Public
License v3.0](LICENSE).

**Logos and partner marks are excluded from the GPL.** The AAGI logo and
the GRDC and strategic partner logos (Adelaide University, Curtin
University, the University of Queensland), including
`assets/aagi-logo-white.svg`, `assets/aagi-logo.webp` and
`assets/AAGI_GRDC_Strategic_Partners_Block_2026_(Portrait).svg`, remain
the sole copyright of the GRDC, AAGI and its strategic partners. They are
included for use on this AAGI website only and are not licensed for
public use: any reproduction, modification or sharing outside an AAGI
context must first be approved by the GRDC and the AAGI strategic
partners. See the [AAGI Style Guide and
Logos](https://github.com/AAGI-AUS/AAGI-Style-Guide-and-Logos#copyright-and-usage-restrictions)
repository.
