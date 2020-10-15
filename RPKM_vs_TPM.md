#rm(list=ls(all=TRUE))
gene<-read.table("Gene.txt", header=TRUE)
count<-read.table("Counts.txt",header=TRUE)

## RPKM calulation
rpkm <- function(count, lengths) {
  #rate <- count / lengths 
  #rate / sum(count) * 1e6
  PMSF<-sum(count)/1000000
  RPM<-count/PMSF
  RPM/lengths
    
}

rpkms <- apply(count, 2, function(x) rpkm(x, gene$Length))
row.names(rpkms)<-gene$genes
write.table(rpkms,"Normalized_rpkms")

## TPM calculation
tpm <- function(count, lengths) {
 # rate <- count / lengths
  #rate / sum(rate) * 1e6
  LenKb<-lengths/1000
  RPK<-count/LenKb
  PMSF<-sum(RPK)/1000000
  RPK/PMSF
  
}
tpms <- apply(count, 2, function(x) tpm(x, gene$Length))
class(tpms)
row.names(tpms)<-gene$genes
write.table(tpms,"Normalized_tpm")
