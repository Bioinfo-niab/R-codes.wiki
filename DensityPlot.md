### Density Plot ###########
```datalog<-datap
datalog[,1:36]<- log(datap[1:36],10)
plot (density(datalog$DesirÃ©e), main="Density plot of gene expression profiles", col="red",ylim=c(0,0.5),xlim=c(-2,6), lwd = 2, xlab="Gene Expression")
#### Create a list of 22 colors to use for the lines.
cl <- rainbow(38)
#### Now fill plot with the log transformed coverage data from the
for(i in 1:36) {
  lines(density(datalog[,i]), col = cl[i])
}
  lines(density(datalog[,i]), col = cl[i])
lines(density(datalog$SW93.1015), col = "yellow",lwd = 2)
legend("topright", c("DesirÃ©e","SW93-1015"), horiz=FALSE,  lwd=c(2,2),  col=c("red","yellow"))
```

### Heatmap of sample-to-sample distances using the rlog-transformed values.####
``` 
library("pheatmap")
library("RColorBrewer")
data<- read.csv ("Genotype_FPKM5Line8.csv", sep=",",header=TRUE, stringsAsFactors = FALSE) #load data trait wise (trait as column)
head(data); dim(data); str(data);names(data);rownames(data)
data$Sapomira<-NULL
datap<-data[1:18524,2:37]
datapt<-t(datap)
dataps<-scale(datapt, center = TRUE, scale = apply(datapt, 2, sd, na.rm = TRUE)) 
sampleDists <- dist(dataps)
sampleDistMatrix <- as.matrix( sampleDists )
rownames(sampleDistMatrix) <- rownames(datap)
colnames(sampleDistMatrix) <- NULL
colors <- colorRampPalette( rev(brewer.pal(9, "Blues")) )(255)
pheatmap(sampleDistMatrix, clustering_distance_rows = sampleDists, clustering_distance_cols = sampleDists, 
         col = colors, clustering_method ="complete",cutree_rows = 4)
```