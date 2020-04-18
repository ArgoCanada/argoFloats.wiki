I have wondered for a *long* time how to build vignettes in RStudio, and also how to install them.  I think the following works, but I am not entirely sure.

**Step 1.** First, ensure that the vignette actually builds, by loading `argoFloats.proj` into RStudio.  Depending on the OS, that will probably set the working directory correctly to the `argoFloats` source directory, but, if not, do so.  Then, open the  `vignettes/argoFloats.Rmd` file and click the icon to "knit" it.  If this fails, or if you are displeased with the vignette, stay at this step, editing and building until you like the result.

**Step 2.** Still in the RStudio and still in the `argoFloats` working directory, do
```R
devtools::build_vignettes()
```
To build the vignettes.  This can be slow.  After a while, you should see
```R
Moving argoFloats.html, argoFloats.R to doc/
Copying argoFloats.Rmd to doc/
```
which tells you that this has worked. Do not proceed to further steps until this works without error.  Go back to step 1 to fix any problems.

**Step 3.** Again, still in Studio and the `argoFloats` working directory, do
```R
devtools::build()
devtools::load_all()
```

At this stage, I think vignette will be built into the package, and that you will be able to use
```R
browseVignettes('argoFloats')
```
to see the vignette.

**PROVISO.** The above is just a set of notes, from a session where I got something that seemed to work.  This needs verification.