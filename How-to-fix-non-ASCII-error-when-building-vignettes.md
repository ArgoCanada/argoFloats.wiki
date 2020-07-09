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

Below is how to determine where the problem arises:

```
$ Rscript -e 'tools::showNonASCIIfile("vignettes/qc.Rmd[0/193]
260: 1.Wong, Annie, Robert Keeley, Thierry Carval, and Argo Data Management Team. <e2><80><9c>Argo Quality Control Manual for CTD and Trajectory Data,<e2><80><9d> January 1, 2020. https://archimer.ifremer.fr/doc/00228/33951/.
```

This tells us there is a problem with the quotation marks used in Zotero. To then solve this issue, at the beginning of the Rmarkdown in the YAML, change %\VignetteEncoding[utf-8]{inputenc} to %\VignetteEncoding{UTF-8}