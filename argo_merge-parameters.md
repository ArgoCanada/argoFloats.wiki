[[Merge Argo]]

```
d<- read.csv('C:/Users/harbinj/Downloads/argo_merge-profile_index.txt.gz', header=FALSE, skip=9)
param <- d$V8
p<- as.character(param)
sort(unique(unlist(strsplit(p, ' '))))
```
 [1] "BBP470"             "BBP532"            
 [3] "BBP700"             "BBP700_2"          
 [5] "BISULFIDE"          "CDOM"              
 [7] "CHLA"               "CNDC"              
 [9] "CP660"              "DOWN_IRRADIANCE380"
[11] "DOWN_IRRADIANCE412" "DOWN_IRRADIANCE443"
[13] "DOWN_IRRADIANCE490" "DOWN_IRRADIANCE555"
[15] "DOWNWELLING_PAR"    "DOXY"              
[17] "DOXY2"              "DOXY3"             
[19] "NITRATE"            "PH_IN_SITU_TOTAL"  
[21] "PRES"               "PSAL"              
[23] "TEMP"               "TURBIDITY"         
[25] "UP_RADIANCE412"     "UP_RADIANCE443"    
[27] "UP_RADIANCE490"     "UP_RADIANCE555" 