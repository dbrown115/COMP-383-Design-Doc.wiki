Welcome to the COMP-383-Design-Doc wiki!

**### Overview:**
Many microorganisms, such as bacteria or fungi, have a very similar morphology and may display similar characteristics which can make it hard to differentiate between the two species. However, with tools such as  Average Nucleotide Identity (ANI), it has been made possible to compare the similarity of different genomes at the nucleotide level. ANI works by comparing two homologous sections of the genomes that one is comparing and then it calculates the percentage of matching nucleotides to the total nucleotides. Thus, a higher ANI score means that the genomes of the two species being compared are more similar. In general an ANI score of >95% indicates that the genomes being compared are genomes of the same species while a score of < 90% indicates that there are two different species. 

The success of ANI has brought more specific ANI tools such as ANIb, ANIm, OrthoANIb, FastANI, skani, and many more. These different tools utilize different softwares to allow for higher accuracy and in some cases a faster response. ANIb works by breaking genomes into fragments of about 1020bp and then runs BLAST to find the best alignment and runs ANI. ANIb has a higher accuracy than ANI, but it does utilize more CPU and is a slower process. ANIm utilizes the software MUMmer which is a tool designed for a fast alignment of DNA or protein sequences and it works by finding the maximal exact matches for the genomes and then generates an ANI score. OrthoANIb works by comparing orthologous genes and then generates an ANI score. FastANI works by converting the sequences into kmers, typically at a length of 21bp, and then uses the software MASHmap to find conserved, orthologous genomic regions between the two genomes and then calculates the similarity. Lastly, skani operates by using sparse-kmers to quickly locate homologous regions between genomes and then use ANI to find the similar portions. Skani is a faster option instead of FastANI, but it is less accurate. 

While ANI has been an efficient tool that has helped to differentiate species in microbiology, there are some flaws in the ANI tools. A previous study by Palmer suggests that different ANI tools can produce different thresholds that will provide different results when comparing multiple genomes. The study showed that the >95% threshold is not enough to confidently claim that the genomes being compared are part of the same species, but instead shows that ANI should be used in addition to studying phylogenetic analysis, evolutionary relationships, and phenotypic data. Our approach to studying these ANI tools will center on comparing the Mycobacterium tuberculosis complex, Streptomyces, and Streptococcus. We will utilize different ANI tools to see how the results differ between these genera and come to a conclusion about which ANI tools would be the most beneficial to use for specific genomes. 


**### Context** (1 pt)
We’re going to have multiple closely related bacteria genomes. We will check to see if the average nucleotide identity (ANI) is > 95% ANI.  If the ANI is, they are commonly considered the same species. We will also test the many different ways to find an ANI. Such as ANIb, ANIm, OrthoANIu, OrthoANIB, FastANI, skani, and more to see if the ANI’s are consistent and also to see if any discrepancies occur between the different methods.


**### Goals** (1 pt)

Test these different ANI tools to assess and how they compare to each other
Test how they compare to the 95% threshold
See if this is consistent from one genus to another.
