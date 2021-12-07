[![gust logo](https://raw.githubusercontent.com/pdimens/gust/main/.other/gust.svg)](https://github.com/pdimens/gust/blob/main/README.md#installation)

An easy breezy snp-based whole genome phylogenetic pipeline 

Gust is _really_ easy to use, so there isn't a ton to write in this wiki. It is built using preexisting software, so I want to make the effort to acknowledge the hard work of all the teams and individuals involved in building their respective applications.

### [Snakemake](https://github.com/snakemake/snakemake)
The workflow language in which gust is written
- Köster, Johannes, and Sven Rahmann. "Snakemake—a scalable bioinformatics workflow engine." Bioinformatics 28.19 (2012): 2520-2522.

### [seqtk](https://github.com/lh3/seqtk)
Converts fasta files to fastq format

### [seqkit](https://github.com/shenwei356/seqkit)
Creates the sliding window fragments
- Shen W, Le S, Li Y, Hu F (2016) SeqKit: A Cross-Platform and Ultrafast Toolkit for FASTA/Q File Manipulation. PLOS ONE 11(10): e0163962. https://doi.org/10.1371/journal.pone.0163962

### [bwa-mem2](https://github.com/bwa-mem2/bwa-mem2)
Maps the genome fragments onto the reference genome
- Vasimuddin Md, Sanchit Misra, Heng Li, Srinivas Aluru. Efficient Architecture-Aware Acceleration of BWA-MEM for Multicore Systems. IEEE Parallel and Distributed Processing Symposium (IPDPS), 2019. 

### [samtools](http://www.htslib.org/)
Filters, compresses, sorts, merges, and indexes the alignments
- Danecek P, Bonfield JK, Liddle J, Marshall J, Ohan V, Pollard MO, Whitwham A, Keane T, McCarthy SA, Davies RM, Li H, Twelve years of SAMtools and BCFtools, GigaScience (2021) 10(2) giab008 [33590861]

### [freebayes](https://github.com/freebayes/freebayes)
Splits the reference genome into equal segments, calls the snps
- Garrison E, Marth G. Haplotype-based variant detection from short-read sequencing. arXiv preprint arXiv:1207.3907 [q-bio.GN] 2012

### [GNU parallel](https://www.gnu.org/software/parallel/)
Controls the parallelization of freebayes. Often used, rarely cited!
- O. Tange (2011): GNU Parallel - The Command-Line Power Tool, ;login: The USENIX
       Magazine, February 2011:42-47.

### [bcftools](http://www.htslib.org/)
Variant Call Format file compression and filtering
- Danecek P, Bonfield JK, Liddle J, Marshall J, Ohan V, Pollard MO, Whitwham A, Keane T, McCarthy SA, Davies RM, Li H, Twelve years of SAMtools and BCFtools, GigaScience (2021) 10(2) giab008 [33590861]

### [MAFFT](https://mafft.cbrc.jp/alignment/software/)
Performs the multiple-sequence alignment of the SNPs
- Kazutaka Katoh, Daron M. Standley, MAFFT Multiple Sequence Alignment Software Version 7: Improvements in Performance and Usability, Molecular Biology and Evolution, Volume 30, Issue 4, April 2013, Pages 772–780, https://doi.org/10.1093/molbev/mst010 

### [RaxML-NG](https://github.com/amkozlov/raxml-ng)
Builds and bootstraps the phylogenetic trees
- Alexey M Kozlov, Diego Darriba, Tomáš Flouri, Benoit Morel, Alexandros Stamatakis, RAxML-NG: a fast, scalable and user-friendly tool for maximum likelihood phylogenetic inference, Bioinformatics, Volume 35, Issue 21, 1 November 2019, Pages 4453–4455, https://doi.org/10.1093/bioinformatics/btz305

### [gotree](https://github.com/evolbioinfo/gotree)
Final tree plotting