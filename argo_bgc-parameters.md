**List of parameters**

```R
sort(unique(unlist(strsplit(ai@data$index$parameters, ' '))))
 [1] "BBP470"                                    
 [2] "BBP532"                                    
 [3] "BBP700"                                    
 [4] "BBP700_2"                                  
 [5] "BETA_BACKSCATTERING470"                    
 [6] "BETA_BACKSCATTERING532"                    
 [7] "BETA_BACKSCATTERING700"                    
 [8] "BETA_BACKSCATTERING700_2"                  
 [9] "BISULFIDE"                                 
[10] "BPHASE_DOXY"                               
[11] "BPHASE_DOXY2"                              
[12] "C1PHASE_DOXY"                              
[13] "C2PHASE_DOXY"                              
[14] "CDOM"                                      
[15] "CHLA"                                      
[16] "COUNT_DOXY"                                
[17] "CP660"                                     
[18] "DOWN_IRRADIANCE380"                        
[19] "DOWN_IRRADIANCE412"                        
[20] "DOWN_IRRADIANCE443"                        
[21] "DOWN_IRRADIANCE490"                        
[22] "DOWN_IRRADIANCE555"                        
[23] "DOWNWELLING_PAR"                           
[24] "DOXY"                                      
[25] "DOXY2"                                     
[26] "DOXY3"                                     
[27] "FIT_ERROR_NITRATE"                         
[28] "FLUORESCENCE_CDOM"                         
[29] "FLUORESCENCE_CHLA"                         
[30] "FREQUENCY_DOXY"                            
[31] "HUMIDITY_NITRATE"                          
[32] "IB_PH"                                     
[33] "IK_PH"                                     
[34] "LED_FLASHING_COUNT_DOXY"                   
[35] "MOLAR_DOXY"                                
[36] "MTIME"                                     
[37] "NITRATE"                                   
[38] "PH_IN_SITU_FREE"                           
[39] "PH_IN_SITU_TOTAL"                          
[40] "PHASE_DELAY_DOXY"                          
[41] "PHASE_DELAY_DOXY2"                         
[42] "PRES"                                      
[43] "RAW_DOWNWELLING_IRRADIANCE380"             
[44] "RAW_DOWNWELLING_IRRADIANCE412"             
[45] "RAW_DOWNWELLING_IRRADIANCE443"             
[46] "RAW_DOWNWELLING_IRRADIANCE490"             
[47] "RAW_DOWNWELLING_IRRADIANCE555"             
[48] "RAW_DOWNWELLING_PAR"                       
[49] "RAW_UPWELLING_RADIANCE412"                 
[50] "RAW_UPWELLING_RADIANCE443"                 
[51] "RAW_UPWELLING_RADIANCE490"                 
[52] "RAW_UPWELLING_RADIANCE555"                 
[53] "RPHASE_DOXY"                               
[54] "RPHASE_DOXY2"                              
[55] "SIDE_SCATTERING_TURBIDITY"                 
[56] "TEMP_COUNT_DOXY"                           
[57] "TEMP_CPU_CHLA"                             
[58] "TEMP_DOXY"                                 
[59] "TEMP_DOXY2"                                
[60] "TEMP_DOXY3"                                
[61] "TEMP_NITRATE"                              
[62] "TEMP_PH"                                   
[63] "TEMP_SPECTROPHOTOMETER_NITRATE"            
[64] "TEMP_VOLTAGE_DOXY"                         
[65] "TILT"                                      
[66] "TPHASE_DOXY"                               
[67] "TPHASE_DOXY2"                              
[68] "TPHASE_DOXY3"                              
[69] "TRANSMITTANCE_PARTICLE_BEAM_ATTENUATION660"
[70] "TURBIDITY"                                 
[71] "UP_RADIANCE412"                            
[72] "UP_RADIANCE443"                            
[73] "UP_RADIANCE490"                            
[74] "UP_RADIANCE555"                            
[75] "UV_INTENSITY_DARK_NITRATE"                 
[76] "UV_INTENSITY_NITRATE"                      
[77] "VK_PH"                                     
[78] "VRS_PH" 
```

**Table of parameter incidence**

```R
> table(unlist(lapply(ai[["parameters"]], function(s) strsplit(s,split=" ")[[1]])))

            BBP470             BBP532             BBP700           BBP700_2          BISULFIDE 
               409               8028              73817                409                599 
              CDOM               CHLA               CNDC              CP660 DOWN_IRRADIANCE380 
             34507              75926                329               4853              34564 
DOWN_IRRADIANCE412 DOWN_IRRADIANCE443 DOWN_IRRADIANCE490 DOWN_IRRADIANCE555    DOWNWELLING_PAR 
             35784               1220              35784                627              35157 
              DOXY              DOXY2              DOXY3            NITRATE   PH_IN_SITU_TOTAL 
            187239               3657                513              38401              16165 
              PRES               PSAL               TEMP          TURBIDITY     UP_RADIANCE412 
            198410             198410             198410               2109                627 
    UP_RADIANCE443     UP_RADIANCE490     UP_RADIANCE555 
               627                627                627 
```