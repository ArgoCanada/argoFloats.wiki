NOTE: this is a semi-advanced procedure.

The website is created with the `pkgdown` website, which may be installed with
```R
install.packages("pkgdown")
```
which, of course, need not be done for updates to the website.

Updating the website is usually done within the "develop" branch, and then merged into the "master" branch (from which the website is actually built by github). The update is done **in the develop branch** within R with
```R
library(pkgdown)
build_site()
```
which takes a few minutes, as it builds up a series of html files.  Depending on the platform, it may also launch a web-browser window to show you a preview of the site.

Once this is done, leave R and work in the terminal, starting with
```
git pull
```
and a careful examination of the output.  If this output mentions a "merge conflict" then you must resolve it (many websites will tell you the ideas behind this, and the procedures involved.  Once you have it all clear and good, do
```
git add .
git commit -m "a short description of the change"
git push
```
to send your changes for the "develop" branch up to github.com.

Next, switch to the master branch and merge "develop" in.
```
git checkout master
git merge --no-ff develop
```
Note that this second step can cause merge conflicts that you must resolve.  Once things are clean, do
```
git add .
git commit -m "a short description of the change"
git push
```
After this, visit https://argocanada.github.io/argoFloats/index.html to verify that the update has been done, and that you like the change that you've made.