# Install & load packages
packages <- c("fmsb", "dplyr")
lapply(packages, function(p) if (!require(p, character.only = TRUE)) install.packages(p))

library(fmsb)
library(dplyr)

# ---- Simulate beauty preference scores ----
set.seed(1234)
clusters <- data.frame(
  Skincare   = c(8, 5, 3),
  Haircare   = c(4, 8, 6),
  Makeup     = c(6, 4, 9)
)
rownames(clusters) <- c("Cluster 1", "Cluster 2", "Cluster 3")

# ---- Add max/min rows required by fmsb ----
radar_data <- rbind(
  Max = c(10, 10, 10),
  Min = c(0, 0, 0),
  clusters
)

# ---- Radar chart ----
colors <- c(rgb(0.8,0.2,0.2,0.5), rgb(0.2,0.8,0.2,0.5), rgb(0.2,0.2,0.8,0.5))

radarchart(
  radar_data,
  axistype = 1,
  pcol = c("red", "green", "blue"),
  pfcol = colors,
  plwd = 2,
  cglcol = "grey", cglty = 1,
  axislabcol = "grey", caxislabels = seq(0,10,2), cglwd = 0.8,
  vlcex = 1.2,
  title = "Beauty Preference Profiles"
)

legend("topright", legend = rownames(clusters), col = c("red","green","blue"),
       lty = 1, lwd = 2, bty = "n", inset = 0.05)
# sim..
just testing 
