A list of the included institutions in argo_merge file.

```
aii <-getIndex(file='merge', destdir = "~/data/argo")
sort(unique(unlist(strsplit(aii@data$index$institution, ' '))))
```
```
[1] "AO" "BO" "CS" "HZ" "IF" "IN" "JA" "KM" "KO" "ME"
```