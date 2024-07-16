## Create a branch
Eventually the pkgdown site will be deployed from main but it is advisable to make site changes on a branch e.g. pkgdown

```
git branch pkgdown
git checkout pkgdown
```

## Set up pkgdown
Set up the package for publication on GitHub Pages with the [`usethis::use_pkgdown_github_pages()`](https://usethis.r-lib.org/reference/use_pkgdown.html) function.   

You will likely encounter the following error because the repo is a fork:

`Error in stop_bad_github_remote_config(): ...`

It is necessary to [specify a remote *upstream* repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/configuring-a-remote-repository-for-a-fork) that will be synced with the fork. Run the following in the terminal:

`git remote add upstream https:://github.com/beardl-uneca/crvsreportpackage.git`

Then check the upstream repository: `git remote -v`

Then run `usethis::use_pkgdown_github_pages()` in the R console again.

When prompted select `tech-acs/crvsreportpackage = 'origin'` as the 'target'.

## Build the site
Run [`pkgdown::build_site_github_pages()`](https://pkgdown.r-lib.org/reference/build_site_github_pages.html) to build the site.

If you are happy with the results commit and push to the remote repo.

```
git add -A
git commit - m "build pkgdown website"
git push -u origin pkgdown
```

## Final checks
1. Check that a `.nojekyll` file is present in the docs.
2. The /docs folder might not have been pushed to the repo. Update the root `.gitignore` and remove /docs.
3. Deploy GitHub Pages from /docs. Go to `Settings -> Pages -> Deploy from a branch -> pkgdown -> /docs`.
