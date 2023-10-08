1. Change directory to desired output location, e.g.:
```
cd /Users/tsm/Documents/Date/Genomes/M33
```
2. Make 'index' directory
```
mkdir index_overhang100
```
3. Generate reference genome
```
sudo /Users/tsm/STAR-2.7.11a/source/STAR --runThreadN 16 --runMode genomeGenerate --genomeDir /Users/tsm/Documents/Date/Genomes/M33/index_overhang100/index_overhang100 --genomeFastaFiles GRCm39.primary_assembly.genome.fa --sjdbGTFfile gencode.vM33.primary_assembly.basic.annotation.gtf --sjdbOverhang 100
```