# SeqFaiLR
*Tools To Analyse Long Reads Sequencing Error Profile*


Go to [Quick Start] for a short explanation of how SeqFaiLR works.  
See [Details] if you want ... more details!

## About SeqFaiLR
**Github**: [Github](https://github.com/cdelahaye/SeqFaiLR)
**Contact**: [Clara Delahaye](https://github.com/cdelahaye/SeqFaiLR/issues)
​
## Citation
Please cite the following if you use SeqFaiLR in your work:
> Delahaye C, Nicolas J (2021) Sequencing DNA with nanopores: Troubles and biases. PLoS ONE 16(10): e0257521. https://doi.org/10.1371/journal.pone.0257521

## Usage
Algorithms used to analyze Nanopore long reads sequencing error profile. The algorithms have been designed for Nanopore data, but can be applied for other long read data (and short read data too, however the analysis may not be relevant).  
From raw reads and reference genomes, these scripts performs alignment and compute several analysis (low-complexity regions sequencing accuracy, GC bias, links between error rates and quality scores, and so one).

## Requirements
* Python >3.6
  * numpy, matplotlib, os, sys, re, time, datetime, ast, seaborn

​