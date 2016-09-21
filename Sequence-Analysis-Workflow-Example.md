##Background
So you've anxiously been waiting for your PacBio or Illumina sequence data to arrive...until finally, you got yourself some cool sequencing data back! Hm, now I need to assemble these reads into a full sequence.

The follow up workflow will dependent on your secondary analysis approach and various considerations...for this exercise, let's consider we sequenced a strain (*daughter* strain) that you evolved, with specific mutations, from your *parent* strain (this will be your reference) using Illumina paired reads. For practical reasons, let's consider we have our parent's sequence already assembled from a previous sequence run. Thus, this will be a **reference alignment** (reference mapping).

--
>What if I didn't have a reference sequence to use with my sequence reads?

This requires a slight different approach where you would need to perform a [**De novo Assembly**](https://en.wikipedia.org/wiki/Sequence_assembly#De-novo_vs._mapping_assembly).

>>**REMEMBER:** here we assume you have a reference sequence, so we will do a **reference mapping** (read alignment), *not* a de novo assembly.

--
Which ever way you assembled your sequence reads, referenced or de novo, you used a piece of software (check out common [bioinformatic analysis software] (https://github.com/bretonics/Bioinformatics-Software)), that gave you a full sequence--hopefully your great assembly resulted in 1 contig. Don't worry if this is not the case, it's usually not.

Whether you used Illumina or PacBio sequence reads (or maybe a combination of both), the result is the same: you have an assembled sequence from your sequencing data. 

We extrapolate from this  with the following workflow.



##Intro
We briefly consider what to do once we get our sequence data.

1. Reference alignment
2. Check alignment
3. Call SNPs/Variants

###Data
For the purposes of this exercise, we will obtain publicly available sequencing data from NCBI's [Sequence Read Archive (SRA)](http://www.ncbi.nlm.nih.gov/sra). Specifically, let's use a MG1655 strain that has been sequenced:
- Sequence Run- [SRR3226042](http://trace.ncbi.nlm.nih.gov/Traces/sra/?run=SRR3226042) from experiment [SRX1632063](http://www.ncbi.nlm.nih.gov/sra/SRX1632063[accn])
- Reference- [Escherichia coli str. K-12 substr. MG1655] (http://www.ncbi.nlm.nih.gov/nuccore/985533865?report=fasta)

Sequence data is very large! However, NCBI has provided a nice toolkit to handle these large files. Stored in a [XML schema](http://www.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=xml_schemas), we can use `prefetch` or/and `fastq-dump` to obtain the sequencing data for a run just using the SRA run (SRR3226042).

>What's the difference between `prefetch` and `fastq-dump`?
>>Prefetch creates a local cache of the SRA Run archive. It is not necessary but would help if you are running a lot of analysis over the Run. All of the SRA tools automatically resolve the file location (this can be configured using `vdb-config -i` (**leave as is**)– if you prefetched it, then it will use your local copy, if not, it fetches data from NCBI servers.

#####Prefetch

	prefetch -c SRR3226042&

>**Let's dissect the command:**
- `-c` Double-check all refseqs
- `&` Sends job to background

#####Fastq-dump
	fastq-dump --split-files SRR3226042.sra

>**Let's dissect the command:**
- `--split-files`  Dump each read into separate files, each receiving a suffix corresponding to read number

	fastq-dump --fasta SRR3226042.sra

>**Let's dissect the command:**
- `--fasta` FASTA only, no qualities

##Software
For this analysis we will be using the following programs from the [bioinformatic analysis software](https://github.com/bretonics/Bioinformatics-Software) list.

| Programs       | Description    | Source           |
| :------------- | :------------- | :-------------   |
| [Bowtie](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)| An ultrafast and memory-efficient tool for aligning sequencing reads to long reference sequences. | [Download](https://sourceforge.net/projects/bowtie-bio/files/latest/download?source=files)|
| [Samtools](http://www.htslib.org/) | A suite of programs for interacting with high-throughput sequencing data. It consists of three separate repositories:<br><br>**Samtools:** Reading/writing/editing/indexing/viewing SAM/BAM/CRAM format.<br><br>**BCFtools:** Reading/writing BCF2/VCF/gVCF files and calling/filtering/summarising SNP and short indel sequence variants.<br><br>**HTSlib:** A C library for reading/writing high-throughput sequencing data. | [Download](http://www.htslib.org/download/)
| [MUMmer Package] [mummer]| Ultra-fast alignment of large-scale DNA and protein sequences. A system for rapidly aligning entire genomes, whether in complete or draft form. <br><br>**MUMmer** is a suffix tree algorithm designed to find maximal exact matches of some minimum length between two input sequences.<br><br>**NUCmer** is a standard DNA sequence alignment. It is a robust pipeline that allows for multiple reference and multiple query sequences to be aligned in a many vs. many fashion.<br><br>**PROmer** is like NUCmer with one exception - all matching and alignment routines are performed on the six frame amino acid translation of the DNA input sequence. | [Download] (https://sourceforge.net/projects/mummer/files/latest/download?source=files)
| [QUAST] [quast] | Evaluates genome assemblies. | [Download] (https://sourceforge.net/projects/quast/files/latest/download?source=files)
| [Mauve] [mauve] | A system for constructing multiple genome alignments in the presence of large-scale evolutionary events such as rearrangement and inversion. | [Download](http://darlinglab.org/mauve/download.html)
| [SRA Toolkit] (http://www.ncbi.nlm.nih.gov/books/NBK242621/) | The SRA Toolkit and SDK from NCBI is a collection of tools and libraries for using data in the INSDC Sequence Read Archives. | [Download] (http://ncbi.github.io/sra-tools/)
| [Seqtk](https://github.com/lh3/seqtk) | Fast and lightweight tool for processing sequences in the FASTA or FASTQ format. | [Git Clone](https://github.com/lh3/seqtk.git)

---
##Analysis

###1. Reference Alignment
####Bowtie2

>**Usage:** Align (map) your reads to the reference genome and create a **referenced based assembly**.

#####Index Reference Genome

	bowtie2-build -o 3 <reference> <index_base>

>**Let's dissect the command:**
- `bowtie2-build` builds an index [FM Index](http://portal.acm.org/citation.cfm?id=796543) (based on the [Burrows-Wheeler Transform](http://en.wikipedia.org/wiki/Burrows-Wheeler_transform)) for the reference genome to keep its memory footprint small.
- `-o 3` flag samples SA every 2^<int> BWT chars (default: 5)

#####Align Reads

	bowtie2 -x <index_base> -1 <reads_1.fastq> -2 <reads_2.fastq> -S assembly.sam

>**Let's dissect the command:**
- `-x` provides the base index name created with `bowtie2-build`
- `-1` 1st Illumina paired read
- `-2` 2nd Illumina paired read
- `-S` File for SAM output (default: stdout)

<br>
####Samtools
>**Usage:** Manipulate the assembly data created from your high-throughput sequencing.

#####Convert SAM to BAM

	samtools view -b assembly.sam > assembly.bam

>**Let's dissect the command:**
- `assembly.bam` is the output from your bowtie2 assembly
- `-b` BAM output
- `>` Redirect stdout

#####Sort BAM File

	samtools sort assembly.bam -o assembly.sorted.bam

>**Let's dissect the command:**
- `-o` Output file name for sorted BAM file

>Creates sorted assembly file *assembly.sorted.bam*

>**NOTE:** The above command  **only** works with samtool versions > 1.0. For legacy versions use: `samtools sort assembly.bam assembly.sorted`


#####Index Sorted BAM

	samtools index assembly.sorted.bam

>The following creates an index for your BAM file, creating file assembly.sorted.bam**.bai**

#####View Alignment

	samtools tview assembly.sorted.bam

>Opens scrollable visual pane of the alignment

[[images/samtools-assembly_tview.png]]

#####Consensus Calling

	samtools mpileup -uf <reference> <assembly.sorted.bam> | bcftools call -c | vcfutils.pl vcf2fq > consensus.fastq

>**Let's dissect the command:**
- mpileup `-u` generates uncompressed VCF/BCF output
- mpileup `-f` [next entry] faidx indexed reference sequence file
- call `-c` consensus caller (previous `bcftools view -cg` command)
- vcfutils.pl `vcf2fq` VCF to FASTQ file conversion
- `>` Redirect stdout

>**NOTE:** The above command  **only** works with samtool versions > 1.0. Legacy versions used: `bcftools view -cg -`


#####Convert FASTQ to FASTA
	seqtk seq -A consensus.fastq > consensus.fasta

>**Let's dissect the command:**
- `seq` transformation of FASTA/Q
- `-A`	FASTA output
- `>` Redirect stdout

<br>
Your **consensus.fasta** file now contains your strain's biological sequence from your reads assembly...You tell your boss the assembly has finished! Now he/she shoots back with:
>How do we know this assembly is right?.

In essence, it should right...right?! However, we can't just take the output as gold truth. We need to check our newly assembled sequence. How? Well, we can align the contig(s) produced in the assembly to a finished [*reference*] sequence.


So what's the deal with checking the assembly? The **problem** is that you don't know if the assembly is working properly or you may want to look for differences between your *parent* strain and the *daughter* strain you evolved.

The great thing is that you have a reference sequence that you can check your assembly against. This is where **NUCmer**, **QUAST**, and/or **Mauve** come into play.

>**NOTE:** The following steps are **not only** used to check the assembly software. These steps can be performed when comparing strains for evolutionary events, such as genetic modifications you intentionally made. It will help discern if your intended change is evident in your new daughter strain (according to your sequencing), and if other modifications appeared; such as unintended SNPS, variants (INDELS, translocations, and inversions). These can be of great insight as they could related to genotypic effects observed. Why would these happen? Bacteria will try to do anything to survive, so they might mutate, delete, translocate, etc, portions of their genes to help them survive.

Hence, you can do two things here:

1. Check your assembly software using your *parents* sequence data.
2. Compare your new *daughter* strain against the *parent* and look for evolutionary events.

The following steps are essentially the same for both cases, it's just a matter of what you're looking to do. If I want to check whether my program is performing well or see the outputs (say I just installed the [SMRT Analysis](SMRT Analysis) package on my server), then you would check your referenced assembly, using the sequence reads from that same strain, to it's very own reference sequence (choice **1**). If you want to check differences between your *parent* (reference) and your *daughter* (assembly), then you would want to do choice **2**.

You are literally comparing two sequences, whether it's *parent* vs *parent* or *parent* vs *daughter*, it's the same process. Obviously your output will be different, in essence...but what do you think you should expect when aligning your *parent* assembly against the reference (*parent*)? **Hint:** they are the same sequence. It's a good point of reference to help you decipher what the software does and how the results look like.

--
###2. Check Assembly
####NUCmer

>**Usage:** Do a whole genome alignment

#####Map Sequence

Our **reference** here should be the *parent* sequence, while the query is the assembled sequence we obtained previously in our reference alignment, the **consensus** sequence.

	nucmer -maxmatch -c 100 -p nucmer <reference.fasta> <consensus.fasta>

>**Let's dissect the command:**
- `-m` Use all anchor matches regardless of their uniqueness (map all contigs)
- `-c` Sets the minimum length of a cluster of matches (default 65)
- `-p` Set the prefix of the output files (default "out")

#####List Coordinates

	show-coords -r -c -l nucmer.delta > nucmer.coords

>**Let's dissect the command:**
- `-r` Sort output lines by reference IDs and coordinates
- `-c` Include percent coverage information in the output
- `-l` Include the sequence length information in the output
- `>` Redirect stdout

#####Call SNPs

	show-snps -C nucmer.delta > nucmer.snps

>**Let's dissect the command:**
- `-C` Do not report SNPs from alignments with an ambiguous mapping, i.e. only report SNPs from uniquely aligned regions
- `>` Redirect stdout

#####Visualize
MUMmer has a nice utility, `mummerplot`, that lets you view the alignment. It produces a dotplot between both sequences (reference vs. query)

	mummerplot --png --color -p nucmer nucmer.delta

>**Let's dissect the command:**
- `--png` Output in PNG format
- `--color`Color plot lines with a percent similarity gradient or turn off all plot color (default color by match dir)
- `-p` Set the prefix of the output files (default 'out')

[[images/nucmer.png]]

--
###3. SNPs/Variant Calling
####Samtools

#####Variant Calling
	samtools mpileup -uf <reference.fasta> <assembly.sorted.bam> | bcftools call -mv -Oz > variants.vcf.gz

>**Let's dissect the command:**
- mpileup `-u` generates uncompressed VCF/BCF output
- mpileup `-f` [next entry] faidx indexed reference sequence file
- call `-m` alternative model for multiallelic and rare-variant calling
- call `-v` output variant sites only
- call `-Oz` output type: 'z' compressed VCF


---
*<i class="fa fa-pencil-square-o"></i> by [Andres Breton] (http://andresbreton.com)*
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.5.0/css/font-awesome.min.css">


[mummer]: http://mummer.sourceforge.net/
[quast]: http://bioinf.spbau.ru/quast
[mauve]: http://darlinglab.org/mauve/mauve.html