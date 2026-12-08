Make directory for cute SV: 

```
mkdir 03_cutesv 
cd 03_cutesv 
```
Next, lets write a script called cutesv.qsh 
```
nano cutesv.qsh
```
```
#!/bin/bash
#SBATCH --job-name cutesv
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=epolloc3@vols.utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run cutesv on two sequence sets
for BAM in /lustre/isaac24/proj/UTK0505/epolloc3/test3/02_minimap2/*bam
do
 # The */ matches any text ending with a forward slash.
  SAMPLE="${BAM##*/}"
  # second, remove .bam from the file name
  SAMPLE="${SAMPLE%.bam}"

  # We need a working directory, separate for each sample, for cutesv
  mkdir -p ${SAMPLE}_workdir

  cuteSV \
  $BAM \
  /lustre/isaac24/proj/UTK0505/epolloc3/test3/reference/AppSpring_1.0.0_Hap1.Chr.fasta \
  $SAMPLE.vcf \
  ${SAMPLE}_workdir \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8

done

```

now we will use SURVIVOR to look at stats:

```
SURVIVOR stats CherBrave3.vcf -1 -1 -1 CherBrave3.vcf.stats.txt
```
Tot   |  DEL  |	DUP  |	INS  |	INV  |  TRA
|---|---|---|---|---|---|
77886  |	41156  |	174  |	33394  |	334  |	2828  |



next, lets check out 0/0 0/1 1/1 rates

```
grep -c '0/0' *vcf 
grep -c '0/1' *vcf
grep -c '1/1' *vcf
```

0/0 : 3476

0/1 : 40406

1/1 : 33989

Here is the "well behaved" call: 

```
grep '1/1' CherBrave3.vcf | head -n 1000 | tail -n 10
```
here is the output: 
```
AppSpring_1.0.0_Hap1_Chr01	28423087	cuteSV.DEL.659	TCAAAGCACGCCGTTGCTGGGAACCATCATTTTGGC	T	295.8	PASS	PRECISE;SVTYPE=DEL;SVLEN=-35;END=28423122;CIPOS=-0,0;CILEN=-0,0;RE=31;AF=1.0;STRAND=+-	GT:DR:DV:PL:GQ	1/1:0:31:296,79,0:79
```
now, Lets downsample the BAM file to select the alignments that are around the variant.

``` 
cd ../02_minimap2
samtools view  -b -h -o CherBrave3._12Mb.bam CherBrave3.bam AppSpring_1.0.0_Hap1.Chr
samtools index CherBrave3._12Mb.bam
ls -lah Cher*bam
```
Secure copy the files onto laptop (in a new tab)

```
scp epolloc3@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/epolloc3/test3/02_minimap2/CherBrave3_12mb.bam .
scp epolloc3@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/epolloc3/test3/reference/AppSpring_1.0.0_Hap1.Chr.fasta .
scp epolloc3@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/epolloc3/test3/03_cutesv/CherBrave3.vcf .

```
Next, Lets subset chromosome 9 from the vcf file and evaluate the SVs called: 

```
grep -E "^#^|AppSpring_1.0.0_Hap1_Chr09\s" CherBrave3.vcf > CherBrave3.Chr09_only.vcf
SURVIVOR stats CherBrave3.Chr09_only.vcf -1 -1 -1 CherBrave3.Chr09_only.vcf.stats.txt
```
Here is the output table for the Varient calls of the subset on only chromosome 9: 

Tot |	DEL |	DUP |	INS|	INV |	TRA
--|--|--|--|--|--|
6038 |	3349 |	13 |	2573 |	19 |	84