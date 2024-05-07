## Original Goal

To add some notation of units to the metadata.json file.

## Background

There are standards for units - but several of them

* units should be machine readable, so we need a standard
* the standard should include the derived units we need to express
* the standard should be acceptable to tools/languages that will want to read the data
  * Python and R
  * collaborators like Catalyst

Things to look at:

- [UDUNITS2](https://docs.unidata.ucar.edu/udunits/current/#Database)
  - https://cran.r-project.org/web/packages/units/vignettes/measurement_units_in_R.html says works in R
    - " udunits on the other hand is the units standard of choice by the climate science community, and is adopted by the CF (Climate and Forecast) conventions, which mostly uses NetCDF"
  - there are python language packages too
- [pint](https://pint.readthedocs.io/en/stable/getting/overview.html)
  - is python for sure but R = ??
  - used by Catalyst and Datacette. Well, [maybe not](https://github.com/catalyst-cooperative/pudl/issues/1499)
- [UCUM](https://cran.r-project.org/web/packages/units/vignettes/measurement_units_in_R.html#udunits-versus-the-unified-code-for-units-of-measure-ucum) Unified Code for Units of Measure is maybe dead?
  - that R ref says "... links seem to be dead. UCUM is the preferred encoding for standards from the Open Geospatial Consortium"
- https://cf-xarray.readthedocs.io/en/latest/units.html extends pint to be like UDUNITS1
- https://github.com/frictionlessdata/specs/issues/216 and also https://github.com/frictionlessdata/specs/issues/537

## Final Solution

Because the choice of standard was unclear, Ian just picked one from R

https://github.com/acep-uaf/aetr-web-book-2024/issues/40