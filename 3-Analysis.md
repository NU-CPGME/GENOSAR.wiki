# GENOSAR Sequence Analysis Steps
*Version: 2026-10-21.1*

The analysis steps below are performed for each sequenced genome individually.

> [!IMPORTANT]
> Make sure to download the scripts, install software, and set environment variables first! 
> Follow the instructions found on the [GENOSAR Setup](1-Setup) page.

Sequencing and read data processing instructions can be found on the [GENOSAR Sequencing](2-Sequencing) page.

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
> iso="GSAR-XX-KP-00000"
> ```

<br>

## 2. Activate the first conda environment

Also, create the analysis directory:

```Shell
conda activate genosar_pt1_env

mkdir -p $iso
cd $iso
mkdir -p ${iso}_results
mkdir -p temporary_files
```

<br>

## 3.	Use [Nanoplot](https://github.com/wdecoster/nanoplot) to assess read counts and quality

```Shell
nanoplot \
    -t ${gsar_threads} \
    -o temporary_files/01_nanoplot \
    --fastq_rich $reads

cp temporary_files/01_nanoplot/NanoStats.txt ${iso}_results/${iso}_NanoStats.txt
cp temporary_files/01_nanoplot/NanoPlot-report.html ${iso}_results/${iso}_NanoPlot-report.html
```

<br>

## 4. Assemble the genome with [Autocycler](https://github.com/rrwick/Autocycler)

### 4A. Subsamble reads

```Shell
autocycler subsample \
    --reads $reads \
    --out_dir temporary_files/02_read_subsets \
    --genome_size 5500000 \
    --count 6 2> >(tee temporary_files/subsample.err)
mv temporary_files/subsample.err temporary_files/02_read_subsets/
``` 

### 4B. Generate assemblies

```Shell
mkdir -p temporary_files/03_assemblies
for subset in {1..6}
do
    subset=$(printf "%02d" $subset)
    for assembler in flye miniasm raven
    do
    echo -e "\nRunning \e[7;32m${assembler}\e[0m on read subset \e[7;32m${subset}\e[0m"
    autocycler helper \
        ${assembler} \
        --reads temporary_files/02_read_subsets/sample_${subset}.fastq \
        --out_prefix temporary_files/03_assemblies/assembly_${subset}_${assembler} \
        --genome_size 5500000 \
        --read_type ont_r10 \
        --threads ${gsar_threads} \
        > >(tee temporary_files/03_assemblies/assembly_${subset}_${assembler}.out) \
        2> >(tee temporary_files/03_assemblies/assembly_${subset}_${assembler}.err)
    done
done
```

### 4C. Reconcile assemblies

```Shell
autocycler compress \
    --assemblies_dir temporary_files/03_assemblies \
    --autocycler_dir temporary_files/04_autocycler \
    --threads ${gsar_threads}

autocycler cluster --autocycler_dir temporary_files/04_autocycler

for c in temporary_files/04_autocycler/clustering/qc_pass/cluster_*
do
    c_name=`basename $c`
    echo "$c_name"
    autocycler trim -c $c
    autocycler resolve -c $c
    BandageNG image $c/5_final.gfa $c/5_final.png
done

autocycler combine \
    --autocycler_dir temporary_files/04_autocycler \
    --in_gfas temporary_files/04_autocycler/clustering/qc_pass/cluster_*/5_final.gfa

autocycler table > ${iso}_results/${iso}_autocycler.txt
autocycler table -a temporary_files -n $iso >> ${iso}_results/${iso}_autocycler.txt

BandageNG image \
    temporary_files/04_autocycler/consensus_assembly.gfa \
    temporary_files/04_autocycler/consensus_assembly.png
cp temporary_files/04_autocycler/consensus_assembly.png ${iso}_results/${iso}_consensus_assembly.png
```

View the `temporary_files/04_autocycler/consensus_assembly.png` file to quickly assess for assembly issues. See the [View assembly graph in Bandage](https://github.com/rrwick/Autocycler/wiki/How-to-assess-an-Autocycler-assembly#view-assembly-graph-in-bandage) section of the Autocycler wiki for examples of successful and unsuccessful assembly results.

<br>

## 5. Polish with [medaka](https://github.com/nanoporetech/medaka)

```Shell
medaka_consensus \
  -i $reads \
  -d temporary_files/04_autocycler/consensus_assembly.fasta \
  -o temporary_files/05_medaka \
  -t ${gsar_threads} \
  -f --bacteria  
```

<br>

## 6. Rotate sequences with [dnaapler](https://dnaapler.readthedocs.io/en/latest/)

```Shell
dnaapler all \
  -i temporary_files/05_medaka/consensus.fasta \
  -o temporary_files/06_dnaapler \
  -t ${gsar_threads} \
  -a nearest \
  -f
cp temporary_files/06_dnaapler/dnaapler_reoriented.fasta temporary_files/${iso}.fasta
gzip -c temporary_files/${iso}.fasta > ${iso}_results/${iso}.fasta.gz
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
mkdir -p temporary_files/07_analysis
cd temporary_files/07_analysis

busco -i ../${iso}.fasta \
    -m genome \
    -l ${gsar_dir}/databases/busco_downloads/lineages/enterobacteriaceae_odb12 \
    --offline \
    -o busco \
    -c ${gsar_threads}

cp busco/short_summary.specific.enterobacteriaceae_odb12.busco.txt \
  ../../${iso}_results/${iso}_busco.txt
```

<br>

## 9.  Species estimation with [sourmash](https://sourmash.readthedocs.io/en/latest/)

We'll use a [custom Gammaproteobacteria database](Custom-sourmash-database) generated from NCBI reference sequences and override the default threshold of 5 to improve the specificity of the species identification.

```Shell
sourmash sketch dna \
    --name $iso \
    -o ${iso}.fasta.sig \
    ../${iso}.fasta

sourmash lca classify \
    --db ${gsar_dir}/databases/gammaproteobacteria.lca.json.gz \
    --threshold 10 \
    --query ${iso}.fasta.sig | \
    tee ../../${iso}_results/${iso}_sourmash.txt
```

Check the output of the commands to verify the species for the next two steps. 

<br>

## 11. Set species variables for subsequent steps

> [!NOTE]
> This step will take the species from the isolate ID you set in Step 1 above and apply it to the commands in Steps 11 and 12. If the isolate ID doesn't follow the GENOSAR standard naming conventions in [this document](2-Sequencing) or is a species other than K. pneumoniae or E. coli you will have to manually adjust the species in Step 11 (`-o`) and Step 12 (`-O`).

```Shell
species=""
iso_code=""
if [[ $iso = GSAR-??-EC-* ]]; then
     species="Escherichia"
     iso_code="EC"
     echo -e "\nVariable set. \$species: $species \$iso_code: $iso_code\n"
elif [[ $iso = GSAR-??-KP-* ]]; then
    species="Klebsiella_pneumoniae"
    iso_code="KP"
    echo -e "\nVaribles set. \$species: $species \$iso_code: $iso_code\n"
else
    echo -e "\n\e[4;31mWARNING:\e[0m Expected species not identified in '$iso'. \$species and \$iso_code variables must be set manually\n"
fi
```

## 11. Multi-locus sequence typing

> [!NOTE]
> Options for `-o` are "**KP**" or "**EC**"

```Shell
perl ${gsar_dir}/scripts/mlst_profiler/mlst_profiler.pl \
    -o ${iso_code} \
    -f ../${iso}.fasta | \
    tee ../../${iso}_results/${iso}_mlst.txt
```

<br>

## 12. Resistance factor identificaiton with [AMRFinder](https://www.ncbi.nlm.nih.gov/pathogens/antimicrobial-resistance/AMRFinder/)

> [!NOTE]
> Options for `-O` are "**Klebsiella_pneumoniae**" or "**Escherichia**"

```Shell
amrfinder \
    -O ${species} \
    -n ../${iso}.fasta \
    --name $iso \
    --plus | \
    tee ../../${iso}_results/${iso}_amrfinder.txt 
```

<br>

## 13. Plasmid typing with [PlasmidFinder](https://github.com/genomicepidemiology/plasmidfinder) (NEW)

> [!NOTE]
> If you set up the GENOSAR conda environments before November 2026, you will need to install PlasmidFinder before running this step. Follow the directions in the GENOSAR Environment Setup page [here](1-Setup#Additional-steps). 

```Shell
python -m plasmidfinder \
  -i ../KP_test_2.fasta \
  -o output \
  -p ${gsar_dir}/databases/plasmidfinder_db \
  -x > results.json
cp results_tab.tsv ../../${iso}_results/${iso}_plasmidfinder.txt

cd ../..
```

<br>

## 14. Verify outputs and upload data

There will be two directories in the directory named after the `$iso` variable you set in Step 1 above (for example, "GSAR_XX_KP_00000"):

Directory | Description
--- | ---
GSAR_XX_KP_00000_results | Contains the final output data for upload to REDCap
temporary_files | Contains intermediate files and directories. Can be deleted after verifying the contents of the "_results" directory above. 

In the "_results" directory you should find the following files, each with the isolate name as prefix:

File | Description
--- | ---
_amrfinder.txt | Antimicrobial resistance genes and mutations
_autocycler.txt | Genome assembly statistics
_busco.txt | Assembly quality assessment
_consensus_assembly.png | Genome assembly contiguity image produced by Bandage
_mlst.txt | Multi-locus sequence type
_NanoStats.txt | Sequence read quality trimming report (text version)
_NanoPlot-report.html | Sequence read quality trimming report (html version)
_plasmidfinder.txt | Plasmid type assignments
_sourmash.txt | Species assignment
.fasta.gz | Genome assembly sequence. File compressed with gzip

If all files are present the "_results" directory can be zipped and uploaded to REDCap.

```Shell
zip -r ${iso}_results.zip ${iso}_results
```