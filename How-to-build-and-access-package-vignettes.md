I have wondered for a *long* time how to build vignettes in RStudio, and also how to install them.  I think the following works, but I am not entirely sure.

### Build step 1

Before trying anything else, you should first ensure that the vignette actually builds, by loading `argoFloats.proj` into RStudio.  Depending on the OS, that will probably set the working directory correctly to the `argoFloats` source directory, but, if not, do so.  Then, open the  `vignettes/argoFloats.Rmd` file and click the icon to "knit" it.  If this fails, or if you are displeased with the vignette, stay at this step, editing and building until you like the result.

### Build step 2

Still in the RStudio and still in the `argoFloats` working directory, do
```R
devtools::build_vignettes()
```
To build the vignettes.  This can be slow.  After a while, you should see
```R
Moving argoFloats.html, argoFloats.R to doc/
Copying argoFloats.Rmd to doc/
```
which tells you that this has worked. Do not proceed to further steps until this works without error.  Go back to step 1 to fix any problems.

### Build step 3

Again, still in Studio and the `argoFloats` working directory, do
```R
devtools::build()
devtools::load_all()
```

### Accessing the vignette

At this stage, I think vignette will be built into the package, so you'd think that
```R
library(argoFloats)
browseVignettes('argoFloats')
```
would let you see the vignette, but for some reason you must add an extra step:
```R
library(argoFloats)
devtools::load_all()
browseVignettes('argoFloats')
```

### Caveats
1. I have *no idea* why the `library()` call doesn't work by itself.
2. I do not know whether this process will affect what happens if the package is submitted to CRAN.  I think it might break something, actually, because CRAN has limits on documentation.
