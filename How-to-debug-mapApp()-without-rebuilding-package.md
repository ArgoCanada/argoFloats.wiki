It can take a minute or two to build the package (depending on whether you're rebuilding vignettes, which requires a full index download), and this can be annoying in testing out small changes to `mapApp()`.  But there's a faster way!

Here's how. In R, do
```R
library(argoFloats)
ishiny::shinyOptions(age=10, destdir="~/data/argo",argoServer=argoDefaultServer(),colLand="lightgray",debug=0)
```
(change the `debug` if you wish) and then navigate to the `inst/shiny/mapApp` directory, and do as follows in R to launch `mapApp()`
```R
runApp()
```

If you change the code in `app.R`, just reload by running `runApp()` again.  Since the data will be cached in the session, it will launch in seconds.
