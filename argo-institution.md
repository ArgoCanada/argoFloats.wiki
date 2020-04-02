```
aiIndex <- getIndex(file='argo', destdir='~/data/argo')
sort(unique(unlist(strsplit(aiIndex@data$index$institution, ' '))))
```

```
[1] "AO" "BO" "CS" "HZ" "IF" "IN" "JA" "KM" "KO" "ME" "NM"
```