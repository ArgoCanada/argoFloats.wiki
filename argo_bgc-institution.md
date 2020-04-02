```
aib <- getIndex(file='bgc', destdir='~/data/argo')
sort(unique(unlist(strsplit(aib@data$index$institution, ' '))))
```

```
[1] "AO" "BO" "CS" "HZ" "IF" "IN" "JA" "KM" "KO" "ME"

```