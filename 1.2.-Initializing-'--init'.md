## How to run it?
```bash
./seqfailr --init
# or
./seqfailr -i # short option
```

> /!\ You have to run this script before any other one

## What does it do?
 * Install Minimap2 
   [Minimap2](https://lh3.github.io/minimap2/minimap2.html) will be used to align reads against their reference genome.  
   If it is not already installed, it will download it in `./Scripts/minimap2/`
 * Ask you if you want to group species 
   You can create groups in order to merge results of species on graph outputs. You can choose to either:  
    1. group all species together (i.e. one group: all results will be merged)  
    2. do not group species (i.e. one group for each species: results of each species will be plotted individually)  
    3. create custom groups: then you will be asked to assign a group identifier for each species, and results will be merged for each group  
   It will assign a color to each group, for future graph outputs. When species are merged, results are computed as the median.  
   > **What if I want another color or to modify a group?**
     You can still edit the species groups afterwards: just edit the tab-separated file `./Data/species_groups.txt`  
     You can change group name, group composition, colors (in hexadecimal format)  
    Columns of this file are: Group name, Species name, Hexadecimal color of group
 * Assign a color to each species 
   For some graph, each species will be plotted anyway. The script will assign a color to each species according to GC content of their reference genome.
   > **What if I want other colors?**  
   Here again, colors can be changed by overwriting the associated tab-separated file `./Data/species_color_GC.txt`  
   Columns of this file are: Species name, Hexadecimal color, GC content  
 * Finally, checks that every species is associated to a reference genome (with identical naming), and compute reverse complement of reference genome for future alignment steps.