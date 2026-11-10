Make a directory for fastplong 
```
mkdir 01_fastplong
cd 01_fastplong
```
create a slurm script to run fastplong
```
fastplong.qsh 

nano fastplong.qsh 

#!/bin/bash
#SBATCH --job-name fastplong
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=youruserid@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run fastplong on each of two sequence sets
fastplong \
  --in /lustre/isaac24/proj/UTK0505/module3_data/AppSpring2.fq.gz \
  --out AppSpring2.trimmed.fq.gz \
  --html AppSpring2.trimmed.html \
  --thread 10
fastplong \
  --in /lustre/isaac24/proj/UTK0505/module3_data/CherBrave3.fq.gz \
  --out CherBrave3.trimmed.fq.gz \
  --html CherBrave3.trimmed.html \
  --thread 10
```

Run the script 
```
sbatch fastplong.qsh
```

to check on the queue:
```
squeue -u epolloc3
```
