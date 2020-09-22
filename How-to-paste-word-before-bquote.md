Hi Team,

This wiki is more or less a note for myself. This code is getting changed in subset.R, however, I didn't want to lose what I learned. It should be noted that in this case, 'x' is an argos type object.

if ((parameter %in% knownParameters)) {
                      X <- x
                      U <- x[['units']][[1]][[parameter]]$unit[[1]]
                      pressure <- unlist(x[['pressure']])
                      p <<- unlist(x[[parameter]])
                      xlab <-  bquote(.(parameter)*" ["*.(U)*"]")
                      plot(p, pressure, ylim=rev(range(pressure, na.rm=TRUE)), type="p", xlab = xlab, ylab='Pressure [dbar]')
