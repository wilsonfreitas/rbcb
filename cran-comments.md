## Resubmission

This is a resubmission. In this version I have:

* Replaced the `Author:` and `Maintainer:` fields with `Authors@R` in DESCRIPTION,
  as asked by the CRAN incoming checks.

## Update

This is an update of rbcb 0.1.14. BCB changed several of its web services, and this
release fixes the functions that stopped working. See NEWS.md for the full list.

## Test environments

* local: Ubuntu 26.04, R 4.5.2
* GitHub Actions: macOS-latest (release), windows-latest (release),
  ubuntu-latest (devel, release, oldrel-1)

## R CMD check results

0 errors | 0 warnings | 0 notes

## Notes for CRAN

* The tests and examples that call the BCB web services use `skip_on_cran()` and
  `\dontrun{}`, because these services are sometimes slow or unavailable.
