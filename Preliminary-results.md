### Dataset:
460,363 proteins in 326 cyanobacterial genetic entities (genomes / plasmids)
44 different families

### Proteins with length range of >=100 & <200 amino acids
109,413 protein (~24%)

all protein were used as input for psiblast against the silencer database (H-NS, stpA, LSR2, MvaT, Rok)
to calculate a pssm matrix that is then use to predict the secondary structure.

For 72,016 (~66%) of 109,413 could a PSSM file be calculated. 

### Usearch Result:
3,184 query sequences as protein secondary structure format agains 72,016 Cyanos sequences
   -> 7,855,657 pairs with identity >=70%
   -> 3,184 query sequences have a hit in 61,505 Cyanos
filter application:
to remove most of the false positives following filter was applied:
pairs that show an alignment to sequences length ratio of <90 were removed!
Identity was normalized by aln to seq length ratio (ident * ratio) and the upper tail of the distribution was kept.
upper tail is defined as mean+3*standard deviation
 - After filtering  6,323 pairs remain with 1,705 query sequences and 307 hits.
The dataset was clustered by mcl (default parameters) which resulted in 108 clusters.
After manual investigation of each cluster to remove false positive clusters by annotation (e.g. hits are ribosomal protein etc...) 40 clusters were kept for further analysis.

Out of 40 clusters 5 show similarity to MvaT sequence structure, 4 to LSR2 and the other 31 to H-NS.

Number of candidate sequences for each putative silencer type:

H-NS: 49

MvaT: 17 (12 different sequences 5 are paralogs)

LSR2: 4

### orthologs search:
all silencer candidates are used to find putative orthologs in prokaryotes

search is done using blastp

blastp -db /mnt/data_shared/ncbi_nr/nr -query subSet_CyanoHns.fasta -evalue 0.005 -outfmt 6 -out hnsBlastP.out -num_threads 60&

blastp -db /mnt/data_shared/ncbi_nr/nr -query subSet_CyanoMVAT.fasta -evalue 0.005 -outfmt 6 -out mvatBlastP.out -num_threads 60&

blastp -db /mnt/data_shared/ncbi_nr/nr -query subSet_CyanoLSR2.fasta -evalue 0.005 -outfmt 6 -out LSR2BlastP.out -num_threads 60&

Results are filtered by identity and alignment length:

cat hnsBlastP.out |awk '{if($3>=25 && $4>=90) print $1"\n"$2}' |sort -u >testHNS.tmp

number of homologous sequences:

 3270 testHNS.tmp

  262 testLSR.tmp

 1723 testMVAT.tmp

#### extract fasta sequence with function annotation and taxonomy id

#### Filter out only homologs in Cyano
Check the taxonomy annotation for the homologous hits and remove all non Cyanobacterial sequences as well as all sequences with length >200 amino acids

testHNS_CyanoOnly.fasta:558

testLSR_CyanoOnly.fasta:48

testMVAT_CyanoOnly.fasta:335

#### Presence of AT hook RGR / QGR
HNS-like sequences are known to posses a so called AT-hook that allows the protein to bind to AT rich DNA sequence.
Test if such AT hook is present in the cyano candidates.

grep "QGR\\|RGR" *_CyanoOnly.fasta |awk -F ':' '{print $1}' |sort -n |uniq -c

     17 testHNS_CyanoOnly.fasta

     17 testMVAT_CyanoOnly.fasta

Candidates with putative AT-hook was found in 17 sequences of MvaT  / H-NS samples

#### Structure analysis / dimerization prediction / ligand binding prediction
This analysis allows to find out if a putative binding sites for nucleotide is present in the candidate sequences.









