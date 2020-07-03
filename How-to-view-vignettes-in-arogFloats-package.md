Step 1: Add a file named 'Makefile' containing the following lines in a directory above your argoFloats

ARGOFLOATSVSN=$(shell awk '/Version/{print($$2)}' argoFloats/DESCRIPTION)

argoFloats: force
	R CMD build argoFloats
	R CMD check --run-donttest --as-cran argoFloats_${ARGOFLOATSVSN}.tar.gz
	R CMD install argoFloats_${ARGOFLOATSVSN}.tar.gz

force:

Step 2: Type `make argoFloats` in a console

Step 3: Type `browseVignettes()` in RStudio