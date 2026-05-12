# GENOSAR Data Conventions and Sequencing Approach

#### 1.  Study naming for isolates and sequences

Isolate and sequence names will consist of four to five identifier sections. Separate identifier sections with dashes "-". 

1. Prefix: **GSAR**
2. Country code 

    Abbv | Country
    --- | ---
    **NG** | Nigeria
    **PE** | Peru
    **PK** | Pakistan
    **ZA** | South Africa
3. Species
    * Primary study:
    
    Abbv | Species
    --- | ---
    **EC** | <i>Escherichia coli</i>
    **KP** | <i>Klebsiella pneumoniae</i>

    * Secondary collections:
    
    Abbv | Species
    --- | ---
    **PA** | <i>Pseudomonas aeruginosa</i>
    **AB** | <i>Acinetobacter baumannii</i> complex
    **KA** | <i>Klebsiella aerogenes</i>
    **KO** | <i>Klebsiella oxytoca</i>
    **CL** | <i>Enterobacter cloacae</i>
    **TM** | <i>Stenotrophomonas maltophilia</i>
    
    
4. Five-digit number (serial or random non-repeating)
5. <i>(Optional)</i> Extra identifier (maximum length 4, numbers [0-9] and/or letters [A-Z])
<br>

Example 1: **GSAR-ZA-KP-01234**<br>
Example 2: **GSAR-PK-EC-86420**<br>
Example 3 with optional identifier: **GSAR-PE-KP-13579-2B**

<br>

#### 2.	MinKNOW basecalling and demultiplexing:

Option | Setting | Notes
--- | --- | ---
**Run name** | GSARseq-XX-YYYY-MM-DD | *Replace "XX" with country code and "YYYY-MM-DD" with the sequencing date. Add any optional modifiers after another dash character.*
**Run limit** | 72 hours
**Pore scan frequency** | 1.5 hrs
**Basecalling** | Super-accurate basecalling 400bps
**Modified basecalling** | Off
**Trim barcodes** | On
**Min Q Score** | 10
**BAM file output** | Off

> [!NOTE]
> For the **Run name** replace the "XX" with the country code and "YYYY-MM-DD" with the sequencing date. Add any optional modifiers after another dash character "-".
> Example: **GSARseq-ZA-2025-09-25**

<br>

**After the sequencing run finishes:** Save and upload the `report.html` file in the output data folder to REDCap

<br>

#### 3.  Create barcode list 

List can be saved as a tab-separated text file. 

Must have at least two columns with first two columns being, in order, "barcode" and "id". Additional columns can be included, if needed. 


<strong> Example: </strong>

*barcodes.txt*

barcode | id
--- | ---
barcode01 | GSAR-ZA-KP-01238
barcode02 | GSAR-ZA-KP-18293
barcode03 | GSAR-ZA-EC-28274

**Upload the `barcodes.txt` file to REDCap.**

<br>

#### 4. Merge pass_filter reads by barcode id

In the run output directory create a directory named `fastq` and combine the demultiplexed read files in `fastq_pass` into separate files named for the isolate IDs. 

For example:

```Shell
cd <GSARseq-XX-YYYY-MM-DD>/no_sample_id/<run_id>

mkdir -p fastq

while read bc id rest
do
    if [ -e fastq_pass/${bc} ]
    then
        cat fastq_pass/${bc}/*.fastq.gz > fastq/${id}.fastq.gz
    else
        echo "WARNING: Barcode id '$bc' not found in fastq_pass"
    fi
done < barcodes.txt 
```

Read files in the `fastq` directory will be assembled and characterized in subsequent steps found here: [Analysis](3-Analysis.md).