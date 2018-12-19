### Dataset:
460,363 proteins in 326 cyanobacterial genetic entities (genomes / plasmids)
44 different families

### Proteins with length range of >=100 & <200 amino acids
109,413 protein (~24%)

all protein were used as input for psiblast against the silencer database (H-NS, stpA, LSR2, MvaT, Rok)
to calculate a pssm matrix that is then use to predict the secondary structure.

For 72,016 (~66%) of 109,413 could a PSSM file be calculated. 

### silencer blast
3184 silencer sequences with sec. structure. were used as query
this results in 131 hits
cat ss_blast.out |awk '{print $2}' |sort -u |wc -l
cat ss_blast.out |awk '{print $2}' |sort -u  > blast_hits.txt

### similarity analysis and clustering


