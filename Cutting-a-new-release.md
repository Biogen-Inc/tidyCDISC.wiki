## Work on `devel` first:

1. Make sure all final PRs are merged into `devel`
1. Work on current `devel` branch (don't create separate branch)
    * run `run_dev.R` to ensure all `.Rd` files are built, increment the pkg version via `usethis::use_version()` using either "patch", "minor", or "major", and then build the doc site using `pkgdown::build_site()`.
    * make sure the `NEWS.md` file is up to date and reads clearly for users. Sometimes bullet points are written in a way that users wouldn't easily understand- try to correct those.
    * make sure there are `testthat` tests for any new functions
    * `git push origin devel`
1. submit PR to merge `devel` into `master` (if it doesn't already exist)
1. Make sure all flavors of R-CMD-CHECK are passing
1. assign a reviewer (or two) to find any issues. 
 

## After merge into `master`:

1. Verify everything looks good on the `{tidyCDISC}` [doc site](https://biogen-inc.github.io/tidyCDISC/). Sometimes it doesn't! Note it may need ~ 5 mins after a merge to `master` before it updates too. Fix any issues that arise.
1. Go back to the `devel` branch and run `usethis::use_version("dev")`, then run `git push origin devel`
1. Open a new 'Next Release' PR that compares `devel` to `master`