# GENOSAR Sequence Analysis Steps

The analysis steps are performed for each sequenced genome. 

> [!IMPORTANT]
> Make sure to download the scripts, install software, and set environment variables first! 
> Follow the instructions found on the [GENOSAR Setup](1-Setup.md) page.

Sequencing and read data processing instructions can be found on the [GENOSAR Sequencing](2-Sequencing.md) page.

<br>

## 1.  Set isolate name and sequence read variables

Examples shown below. Please modify for each sequenced isolate. 

```Shell
iso="GSAR-ZA-KP-01238" ## Example isolate name
reads=$( realpath /path/to/GSAR-XX-YYYY-MM-DD.fastq.gz ) ## Example path to reads
```

> [!NOTE]
> An example dataset is included for testing purposes. Use these commands to run the analysis steps below on the example data:
> ```Shell
> if [ ! -e ${gsar_dir}/examples/KP.fastq.gz ]
> then 
>     cat ${gsar_dir}/examples/KP.fastq.gz.part-* > ${gsar_dir}/examples/KP.fastq.gz
> fi
> reads="${gsar_dir}/examples/KP.fastq.gz"
> iso="KP_test"
> ```

<br>

## 2. Activate the first conda environment

Also, create the analysis directory:

```Shell
conda activate genosar_pt1_env

mkdir -p $iso
cd $iso
mkdir -p ${iso}_results
```

<br>

## 3.	Use [Nanoplot](https://github.com/wdecoster/nanoplot) to assess read counts and quality

```Shell
nanoplot \
    -t ${gsar_threads} \
    -o 01_nanoplot \
    --fastq_rich $reads

cp 01_nanoplot/NanoStats.txt ${iso}_results/${iso}_nanoplot.txt 
```

<br>

## 4. Assemble the genome with [Autocycler](https://github.com/rrwick/Autocycler)

### 4A. Subsamble reads

```Shell
autocycler subsample \
    --reads $reads \
    --out_dir 02_read_subsets \
    --genome_size 5500000 \
    --count 8 2> >(tee subsample.err)
``` 

### 4B. Generate assemblies

```Shell
mkdir -p 03_assemblies
for subset in {1..8}
do
    subset=$(printf "%02d" $subset)
    for assembler in flye miniasm raven
    do
    echo "Running ${assembler} on read subset ${subset}"
    autocycler helper \
        ${assembler} \
        --reads 02_read_subsets/sample_${subset}.fastq \
        --out_prefix 03_assemblies/assembly_${subset}_${assembler} \
        --genome_size 5500000 \
        --read_type ont_r10 \
        --threads ${gsar_threads} \
        > >(tee 03_assemblies/assembly_${subset}_${assembler}.out) \
        2> >(tee 03_assemblies/assembly_${subset}_${assembler}.err)
    done
done
```

### 4C. Reconcile assemblies

```Shell
autocycler compress \
    --assemblies_dir 03_assemblies \
    --autocycler_dir 04_autocycler \
    --threads ${gsar_threads}

autocycler cluster --autocycler_dir 04_autocycler

for c in 04_autocycler/clustering/qc_pass/cluster_*
do
    c_name=`basename $c`
    echo "$c_name"
    autocycler trim -c $c
    autocycler resolve -c $c
    BandageNG image $c/5_final.gfa $c/5_final.png
done

autocycler combine \
    --autocycler_dir 04_autocycler \
    --in_gfas 04_autocycler/clustering/qc_pass/cluster_*/5_final.gfa

autocycler table > ${iso}_results/${iso}_autocycler.txt
autocycler table -a \. -n $iso >> ${iso}_results/${iso}_autocycler.txt

BandageNG image \
    04_autocycler/consensus_assembly.gfa \
    04_autocycler/consensus_assembly.png
```

View the `04_autocycler/consensus_assembly.png` file to quickly check for assembly issues.

<br>

## 5. Polish with [medaka](https://github.com/nanoporetech/medaka)

```Shell
medaka_consensus \
  -i $reads \
  -d 04_autocycler/consensus_assembly.fasta \
  -o 05_medaka \
  -t ${gsar_threads} \
  -f --bacteria  
```

<br>

## 6. Rotate sequences with [dnaapler](https://dnaapler.readthedocs.io/en/latest/)

```Shell
dnaapler all \
  -i 05_medaka/consensus.fasta \
  -o 06_dnaapler \
  -t ${gsar_threads} \
  -a nearest \
  -f
cp 06_dnaapler/dnaapler_reoriented.fasta ${iso}.fasta
gzip -c ${iso}.fasta > ${iso}_results/${iso}.fasta.gz
```

<br>

## 7. Activate the second conda environment

```Shell
conda deactivate
conda activate genosar_pt2_env
```

<br>

## 8. Quality control with [BUSCO](https://busco.ezlab.org/)

Use BUSCO to assess completeness and contamination levels.

```Shell
mkdir -p 07_analysis
cd 07_analysis

busco -i ../${iso}.fasta \
    -m genome \
    -l ${gsar_dir}/databases/busco_downloads/lineages/enterobacteriaceae_odb12 \
    --offline \
    -o busco \
    -c ${gsar_threads}

cp busco/short_summary.specific.enterobacteriaceae_odb12.busco.txt \
  ../${iso}_results/${iso}_busco.txt
```

<br>

## 9.  Species estimation with [sourmash](https://sourmash.readthedocs.io/en/latest/)

We'll use a [custom Gammaproteobacteria database](Custom-sourmash-database.md) generated from NCBI reference sequences and override the default threshold of 5 to improve the specificity of the species identification.

```Shell
sourmash sketch dna \
    --name $iso \
    -o ${iso}.fasta.sig \
    ../${iso}.fasta

sourmash lca classify \
    --db ${gsar_dir}/databases/gammaproteobacteria.lca.json.gz \
    --threshold 10 \
    --query ${iso}.fasta.sig | \
    tee ../${iso}_results/${iso}_sourmash.txt
```

Check the output of the commands to verify the species for the next two steps. 

<br>

## 10. Multi-locus sequence typing

> [!NOTE]
> For the `-o` option, use "**KP**" for *K. pneumoniae* and "**EC**" for *E coli*.

```Shell
perl ${gsar_dir}/scripts/mlst_profiler/mlst_profiler.pl \
    -o KP \
    -f ../${iso}.fasta | \
    tee ../${iso}_results/${iso}_mlst.txt
```

<br>

## 11. Resistance factor identificaiton with [AMRFinder](https://www.ncbi.nlm.nih.gov/pathogens/antimicrobial-resistance/AMRFinder/)

> [!NOTE]
> Options for `-O` are "**Klebsiella_pneumoniae**" or "**Escherichia**"

```Shell
amrfinder \
    -O Klebsiella_pneumoniae \
    -n ../${iso}.fasta \
    --name $iso \
    --plus | \
    tee ../${iso}_results/${iso}_amrfinder.txt 
```