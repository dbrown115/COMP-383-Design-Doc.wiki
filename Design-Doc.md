
### **Overview**

***


Many microorganisms, such as bacteria or fungi, have a very similar morphology and may display similar characteristics which can make it hard to differentiate between the two species. However, with tools such as  Average Nucleotide Identity (ANI), it has been made possible to compare the similarity of different genomes at the nucleotide level. ANI works by comparing two homologous sections of the genomes that one is comparing and then it calculates the percentage of matching nucleotides to the total nucleotides. Thus, a higher ANI score means that the genomes of the two species being compared are more similar. In general an ANI score of >95% indicates that the genomes being compared are genomes of the same species while a score of < 90% indicates that there are two different species. 

The success of ANI has brought more specific ANI tools such as ANIb, ANIm, OrthoANIb, FastANI, skani, and many more. These different tools utilize different softwares to allow for higher accuracy and in some cases a faster response. ANIb works by breaking genomes into fragments of about 1020bp and then runs BLAST to find the best alignment and runs ANI. ANIb has a higher accuracy than ANI, but it does utilize more CPU and is a slower process. ANIm utilizes the software MUMmer which is a tool designed for a fast alignment of DNA or protein sequences and it works by finding the maximal exact matches for the genomes and then generates an ANI score. OrthoANIb works by comparing orthologous genes and then generates an ANI score. FastANI works by converting the sequences into kmers, typically at a length of 21bp, and then uses the software MASHmap to find conserved, orthologous genomic regions between the two genomes and then calculates the similarity. Lastly, skani operates by using sparse-kmers to quickly locate homologous regions between genomes and then use ANI to find the similar portions. Skani is a faster option instead of FastANI, but it is less accurate. 

While ANI has been an efficient tool that has helped to differentiate species in microbiology, there are some flaws in the ANI tools. A previous study by Palmer suggests that different ANI tools can produce different thresholds that will provide different results when comparing multiple genomes. The study showed that the >95% threshold is not enough to confidently claim that the genomes being compared are part of the same species, but instead shows that ANI should be used in addition to studying phylogenetic analysis, evolutionary relationships, and phenotypic data. Our approach to studying these ANI tools will center on comparing the Mycobacterium tuberculosis complex, Streptomyces, and Streptococcus. We will utilize different ANI tools to see how the results differ between these genera and come to a conclusion about which ANI tools would be the most beneficial to use for specific genomes. 


### **Context** 

***

We’re going to have multiple closely related bacteria genomes. We will check to see if the average nucleotide identity (ANI) is > 95% ANI.  If the ANI is, they are commonly considered the same species. We will also test the many different ways to find an ANI. Such as ANIb, ANIm, OrthoANIu, OrthoANIB, FastANI, skani, and more to see if the ANI’s are consistent and also to see if any discrepancies occur between the different methods.


### **Goals** 

***

1. Test different ANI tools to assess how they compare to each other
2. Test how they compare to the 95% threshold
3. See if this is consistent from one genus to another.

### **Proposed Solution** 

The pipeline will require genome assemblies in FASTA format (.fna). These genome assemblies will be downloaded from the NCBI RefSeq database. Multiple genomes will be collected from each genus so that pairwise comparisons can be performed both within species and between species.

The genomes will be organized into directories based on genus to simplify downstream analysis.
Example dataset structure:
data/
mycobacterium/
genome1.fna
genome2.fna
streptomyces/
genome1.fna
genome2.fna
streptococcus/
genome1.fna
genome2.fna
Each genome file will serve as input to the ANI tools used in the analysis.

ANI Tools Used

The pipeline will evaluate several ANI tools mentioned in the course materials and relevant literature. These tools represent different computational approaches for estimating genome similarity.

pyANI (ANIb / ANIm): pyANI is a software package used to calculate ANI using multiple alignment methods. ANIb fragments genomes into ~1020 bp segments and aligns them with BLAST, while ANIm performs whole-genome alignment using the MUMmer alignment program. Since ANIb is typically implemented through pyANI, both ANIb and ANIm will be run using the pyANI framework.

OrthoANIu / OrthoANIb: These methods calculate ANI by identifying orthologous genes between genomes and comparing aligned sequences.

FastANI: FastANI uses k-mer based mapping to rapidly identify homologous genomic regions and estimate ANI between genomes.

skani: skani is a newer ANI estimation tool that uses sparse k-mer comparisons to quickly estimate genome similarity across large datasets.

Using multiple ANI tools allows us to compare different computational approaches and assess their consistency.

Pipeline Workflow

The pipeline will follow a structured workflow consisting of several stages:

Download genome assemblies from NCBI RefSeq

Organize genomes by genus

Generate all pairwise genome comparisons

Run ANI tools (pyANI, FastANI, skani, OrthoANI)

Collect ANI output values

Combine results into summary tables

Compare ANI values across tools and evaluate classifications

Each genome will be compared against every other genome within the dataset, producing a complete set of pairwise genome comparisons.

Running the ANI Tools

Each genome pair will be processed using all ANI methods in order to directly compare their outputs.

Example commands:

pyANI (ANIb / ANIm)
pyani -i genomes/ -o pyani_output/ -m ANIb

FastANI
fastANI -q genome1.fna -r genome2.fna -o fastani_results.txt

skani
skani dist genome1.fna genome2.fna

Each tool will output an ANI similarity value representing the percentage of nucleotide similarity between two genomes.

Output Data

Results from each ANI tool will be stored in separate output directories.

Example output structure:
results/
pyani/
fastani/
skani/
orthoani/

All ANI similarity values will then be compiled into a single summary table that allows direct comparison across tools.

Example output table:

Genome 1 | Genome 2 | ANIb | ANIm | FastANI | skani | OrthoANI

Genome A | Genome B | 96.2 | 95.9 | 96.0 | 95.8 | 96.1

Genome A | Genome C | 91.3 | 90.8 | 91.0 | 90.6 | 91.1

Comparative Analysis

After all ANI values are collected, the results will be analyzed to evaluate the consistency of ANI measurements across tools.
The analysis will focus on the following questions:
Do different ANI tools produce similar similarity values for the same genome pairs?
Do different tools classify genome pairs differently relative to the 95% ANI species threshold?
Does the consistency of ANI tools vary between the three genera analyzed (Mycobacterium, Streptomyces, and Streptococcus)?
By comparing ANI values across methods and taxa, we will determine whether different ANI algorithms produce consistent species classifications or whether discrepancies occur between tools.

***

### **Milestones**

***

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-484f0d89-7fff-91bf-ce72-5f12e2ff406f"><div dir="ltr" style="margin-left:0pt;" align="left">
Week | Day | Notable Dates | Dj | Alina | Adam
-- | -- | -- | -- | -- | --
Week 1 | March 11th |   | Milestones + goals + context + ppt Implementation  Plan | Milestones + design doc overview + ppt Introduction | Milestones + proposed solution + ppt introduction + ppt milestones
Week 1 | March 13th |   | Exported design doc to github, make progress on ppt | Figure out how to load everything into github, make progress on ppt | Export design doc to github, progress ppt
Week 2 | March 18th | Presentation + Design Doc Due | Presentation; | Presentation, | Presentation,
Week 2 | March 20th |   | Test genomes in mycobacterium  with OrthoANIb | Test genomes in mycobacterium with ANIb(pyANI) and ANIm | Test genomes in mycobaterium with FastANI and skani
Week 3 | March 25th | Ib | Test genomes in Streptomyces with OrthoANIb | Test genomes in Streptomyces with ANIb(pyANI) and ANIm | Test genomes in Streptomyces with FastANI and skani
Week 3 | March 27 |   | Test genomes in Streptococcus with OrthoANIb | Test genomes in Streptococcus with ANIb(pyANI) and ANIm | Test genomes in Streptococcus with FastANI and skani
Week 4 | April 1 |   | Test genomes in mycobacterium with MASH | Test genomes in  mycobacterium with sourmash | Test genomes in mycobacterium with Dashing 2
Week 4 | Easter | Easter | Easter | Easter | Easter
Week 5 | April 8th |   | Test genomes in Streptomyces with MASH | Test genomes in  Streptomyces with sourmash | Test genomes in Streptomyces with Dashing 2
Week 5 | April 10th |   | Test genomes in Streptococcus with MASH | Test genomes in streptococcus with sourmash | Test genomes in Streptococcus with Dashing 2
Week 6 | April 15th |   | Compare results within mycobacterium | Compare results within streptomyces | Compare results within Streptococcus
Week 6 | April 17th |   | Generate heat maps and graphs for results | Generate heat maps and graphs for results | Generate heat maps and graphs for results
Week 7 | April 22nd |   | Work and finalize final presentation | Work and finalize final presentation | Work and finalize presentation
Week 7 | April 24th |   | Finish | Finish project | Finish project

</div></b>