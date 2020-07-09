When doing a "Check", if an individual receives the following error:

```R
==> devtools::document(roclets = c('rd', 'collate', 'namespace', 'vignette'))

Updating argoFloats documentation
Loading argoFloats
Writing NAMESPACE
Writing NAMESPACE
Updating vignettes
Rebuilding qc.Rmd
Error in tools::buildVignette(vign, dirname(vign), tangle = FALSE, clean = FALSE) : 
  Vignette 'qc' is non-ASCII but has no declared encoding
Calls: suppressPackageStartupMessages ... roclet_output.roclet_vignette -> vign_update_all -> map_lgl -> .f -> <Anonymous>
Execution halted

Exited with status 1.
```

It is possible to determine where the error is arising by doing the following code in the terminal:

```
$ Rscript -e 'tools::showNonASCIIfile("vignettes/qc.Rmd[0/193]
```
