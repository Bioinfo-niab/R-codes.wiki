## To generate volcano plot

setwd("D:/NIAB/Neelam/Manuscript1/Valcano");dir()
rm(list=ls())

### Click here ot download the data from github 
```
res <- read.table("DEG_WGS.txt.txt", header=TRUE)
res1 <- read.table("DEG_WGS_Qtl.txt", header=TRUE)
DEX_res <- read.delim(file="DEXSeq_DEG_valcano1.txt",header = TRUE, sep = "\t", stringsAsFactors = FALSE)
head(res)

png(file="Valcano_plot_DEG_vs_DEEs.png",width = 14, height = 8, units = 'in', res = 300)
par(mfrow=c(1,2))
# Make a basic volcano plot for DEGs 
with(res, plot(log2FoldChange, -log10(pvalue), pch=20, main="DEGs Jersey vs Kahmiri", xlim=c(-8,8)))
# Add colored points: red if padj<0.05, orange of log2FC>1, green if both)
with(subset(res, padj<.05 ), points(log2FoldChange, -log10(pvalue), pch=20, col="red"))
with(subset(res, abs(log2FoldChange)>1), points(log2FoldChange, -log10(pvalue), pch=20, col="orange"))
with(subset(res, padj<.05 & abs(log2FoldChange)>2), points(log2FoldChange, -log10(pvalue), pch=20, col="green"))
with(subset(res1, padj<.05 & abs(log2FoldChange)>=1), points(log2FoldChange, -log10(pvalue), pch=20, col="blue"))

# Make a basic volcano plot DEEs
with(res, plot(log2FoldChange, -log10(pvalue), pch=20, main="DEEs Jersey vs Kahmiri", xlim=c(-8,8)))
# Add colored points: red if padj<0.05, orange of log2FC>1, green if both)
with(subset(res, padj<.05 ), points(log2FoldChange, -log10(pvalue), pch=20, col="red"))
with(subset(res, abs(log2FoldChange)>1), points(log2FoldChange, -log10(pvalue), pch=20, col="orange"))
with(subset(res, padj<.05 & abs(log2FoldChange)>2), points(log2FoldChange, -log10(pvalue), pch=20, col="green"))
with(subset(res1, padj<.05 & abs(log2FoldChange)>=1), points(log2FoldChange, -log10(pvalue), pch=20, col="blue"))

dev.off()
````