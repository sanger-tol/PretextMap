[![test](https://github.com/wtsi-hpag/PretextMap/actions/workflows/test.yml/badge.svg)](https://github.com/wtsi-hpag/PretextMap/actions/workflows/test.yml)
[![Anaconda-Server Badge](https://anaconda.org/bioconda/pretext-suite/badges/installer/conda.svg)](https://conda.anaconda.org/bioconda)
[![Anaconda-Server Badge](https://anaconda.org/bioconda/pretextmap/badges/downloads.svg)](https://anaconda.org/bioconda/pretextmap)
# PretextMap
Paired REad TEXTure Mapper. Converts SAM or pairs formatted read pairs into genome contact maps. See https://github.com/4dn-dcic/pairix/blob/master/pairs_format_specification.md for pairs format specification.<br/>
Pairs format supported by version 0.04 or later only.

PretextMap is a commandline tool for converting aligned read pairs in either the SAM/BAM/CRAM or pairs format into genomic contact maps (https://github.com/aidenlab/juicer/wiki/Pre, https://higlass.io/).

Data is read from stdin over a unix pipe, eliminating the need for any intermidiate files. Alignments can be read directly from an aligner (<aligner> | PretextMap), from a SAM file (PretextMap < file.sam), from a BAM/CRAM file using samtools (samtools view -h file.bam | PretextMap) or from a pairs file (PretextMap < file.pairs). PretextMap can even be inserted into the middle of existing pipelines by using tee or similar pipe-chaining tricks.

PretextMap comes with no imposed pipeline for processing data. Process your alignments however you want before feeding to PretextMap.

# Bioconda
All commandline Pretext tools for Unix (Linux and Mac) are available on [bioconda](https://bioconda.github.io/).<br/>

The full suite of Pretext tools can be installed with
```sh
> conda install pretext-suite
```
Or, just PretextMap can be installed with
```sh
> conda install pretextmap
```

# Usage
Pipe SAM or pairs formatted read pairs to PretextMap e.g.:<br/>
samtools view -h file.bam | PretextMap<br/>
zcat file.paris.gz | PretextMap<br/>

Important: A SAM header with contig info must be present for SAM format (-h option for samtools).<br/>

Or pipe directly from an aligner e.g. bwa mem ... | PretextMap<br/>

# Options
* -o specifies an output file (required)<br/>
* --sortby sorts contigs by length, name or nosort (default: length)<br/>
* --sortorder ascend or descend (default: descend, no effect if sortby = nosort)<br/>
* --mapq sets a minimum mapping quality filter (default: 0)<br/>
* --min-dist filters out read pairs on the same contig whose mapping positions differ by less than this many base pairs (default: 0, disabled). Pairs on different contigs are unaffected.<br/>
* --mapqLayers comma-separated MAPQ layer thresholds (default: 0,10). Each threshold produces a contact-map layer including read pairs with MAPQ ≥ that value<br/>
* --highRes high resolution output (requires PretextView >=0.2.5)<br/>
* --ultraRes ultra resolution output for maximum detail (requires 40GB RAM)<br/>
* --norm {kl, vcsqrt}: contact normalisation before the square-root fold. `kl` (default) is the original row-maximum equalisation on weighted-median mipmaps. `vcsqrt` builds coarser levels by raw-count 2×2 sums, then applies coverage weights `1/sqrt(coverage)` (bins with no contacts get weight 0).<br/>

By default PretextMap writes two MAPQ layers (0 and 10). No `--mapq` or `--mapqLayers` flags are needed for that case:<br/>
```sh
> samtools view -h file.bam | PretextMap -o map.pretext
```

Custom sorting example:<br/>
```sh
> samtools view -h file.bam | PretextMap -o map.pretext --sortby length --sortorder descend
```

Custom MAPQ layers example:<br/>
```sh
> samtools view -h file.bam | PretextMap -o map.pretext --mapqLayers "0,10,20,30"
```

Single MAPQ layer examples (one threshold only):<br/>
```sh
> samtools view -h file.bam | PretextMap -o map.pretext --mapqLayers 0
> samtools view -h file.bam | PretextMap -o map.pretext --mapqLayers 10
```

VCSqrt normalisation example:<br/>
```sh
> samtools view -h file.bam | PretextMap -o map.pretext --norm vcsqrt
```

Ultra resolution example (for large Hi-C datasets):<br/>
```sh
> samtools view -h file.bam | PretextMap -o map.pretext --ultraRes
```

# Map Format
Contact maps are saved in a compressed texture format (hence the name). Maps can be read by PretextView (https://github.com/sanger-tol/PretextView). Expect pretext map files to take around 30 to 50 M of disk space each.

# Requirements, running
3G of RAM and 2 CPU cores (default). Use 16G RAM for --highRes, 40G RAM for --ultraRes.


## New options, version 1.1.0:<br/>
* --mapqLayers: write multiple MAPQ threshold layers into one `.pretext` (default: 0,10)<br/>
* --norm {kl, vcsqrt}: `kl` is the original row-maximum equalisation; `vcsqrt` uses raw-count sum levels then coverage weights `1/sqrt(coverage)`

## Recent fixes and improvements:<br/>
* **Fixed SAM format header parsing**: Correctly handles SAM format header lines by properly skipping "LN:" prefix when parsing contig lengths from `@SQ` lines
* **Fixed SAM format body line processing**: `ProcessBodyLine` now correctly handles both SAM and pairs formats, with proper parsing of SAM flags, mapping quality, and contig names
* **Improved read buffer error handling**: Enhanced error checking in `FillReadBuffer` with validation for invalid file descriptors and read errors
* **Standardized input handling**: Input is now read exclusively from stdin (via pipes), matching the original design. BAM files should be piped through `samtools view -h`
* **Removed premature format validation**: Fixed issue where SAM format files were incorrectly rejected due to early validation checks
* **Improved pairs file input handling**: Enhanced parsing of pairs format files with better error detection and reporting
* **Robust header line processing**: Improved parsing of `#chromsize:` header lines in pairs format, with proper handling of format declaration and column lines
* **Enhanced input validation**: Added comprehensive validation for position values, contig name parsing, and line format validation with detailed error messages
* **Better error handling**: Extensive null pointer checks, buffer overflow protection, and informative error messages throughout the codebase
* **Improved buffer management**: Increased line buffer size for pairs format (1MB) and improved `GetNextReadBuffer` function for more reliable file reading
* **UTF-8 BOM support**: Automatic detection and skipping of UTF-8 Byte Order Mark (BOM) in input files

## New option, version 0.2.4:<br/>
* --ultraRes: ultra resolution output for maximum detail in contact maps. Requires 40GB RAM (vs 16GB for --highRes, 3GB default). Use for large or high-coverage Hi-C datasets where fine-scale structure is important.

* Long Hi-C data support: PretextMap supports long Hi-C data from mapped BAM files. The line buffer has been increased to 32KB to handle long SAM lines (e.g. from samtools view -h file.bam) produced by long-read Hi-C technologies (e.g. PacBio, Nanopore) where alignments can span many kilobases, without buffer overflow.

## New option, version 0.1.9:<br/>
* --highRes: high resolution output, only supported by PretextView >=0.2.5

## New option, version 0.1:<br/>
* --filterInclude: a comma separated list of sequence names, only these sequences will be included<br/>
* --filterExclude: a comma separated list of sequence names, these sequence will be excluded<br/>

example:<br/>
```sh
> samtools view -h file.bam seq_1 seq_2 | PretextMap -o map.pretext --filterInclude "seq_1, seq_2"
```

Filtering will increase the map resolution, since you're mapping less sequence into a fixed number of bins.<br/>
Note: also filtering with samtools view as in the above example (... seq_1 seq_2) is not nessesary, but is recommended purely for speed (provided your bam file is sorted and indexed).


# Third-Party acknowledgements
PretextMap uses the following third-party libraries:<br/>
* [libdeflate](https://github.com/ebiggers/libdeflate)<br/>
* [mpc](https://github.com/orangeduck/mpc)<br/>
* [stb_sprintf.h](https://github.com/nothings/stb/blob/master/stb_sprintf.h)<br/>
* [stb_dxt.h](https://github.com/nothings/stb/blob/master/stb_dxt.h)

# Installation
Requires:
* clang >= 11.0.0
* meson >= 0.57.1
```bash
git submodule update --init --recursive
env CXX=clang meson setup --buildtype=release --unity on --prefix=<installation prefix> builddir
cd builddir
meson compile
meson test
meson install
```
