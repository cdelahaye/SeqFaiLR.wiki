In this section you will find short descriptions of how to run the pipeline.   
For details on each scripts, see [Detailed] scripts.

**/!\ Please import your data in the correct folders:**
 * _Raw reads_ in `./Data/Raw_reads` ; in fasta or fastq format (some analyses can only be performed with fastq files as they require quality information)
 * _Reference genomes_ in `./Data/Reference_genome`


**/!\ Please pay attention to file naming:**
Raw reads and reference genomes are expected to be named similarly, for example escherichia_coli.fastq for reads, and escherichia_coli.fasta for genome.   
Please avoid spaces and special characters in file names.


For most of analyses, plots are computed and stored in `./Output`.  
You will also find raw results in `./Analysis` directory, from which you can create your own graphics.


## Parameters
For several scripts, there are some preset thresholds that you can modify. Just edit the parameters section in the top of `seqfailr` file. Details are provided for each threshold in associated [Details section].

## How to run ?
There are two ways of running: either step by step, or by `seqfailr --all` command.
 * If you run "manually" each step, be sure you have run _initializing_ and _aligning_ before any other step, these steps are needed to run analyses. Once these two preliminary steps have been performed, you can independently run the following analyses:
    * Quality analysis
    * GC bias analysis
    * Analysis of low complexity sequences, which gathers 3 distinct analyses that you can also run  independently:
        * homopolymer  
        * heteropolymer  
        * trinucleotide repetitions  
 * The `seqfailr --all` command will run all scripts in the correct order