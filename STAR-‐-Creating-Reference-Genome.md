1. Change directory to desired output location, e.g.:
```
cd /Users/tsm/Documents/Date/Genomes/M33
```
2. Make 'index' directory
```
mkdir index
```
3. Generate reference genome
```
./STAR --runThreadN 16 --runMode genomeGenerate --genomeDir /Users/tsm/Documents/Date/Genomes/M33/index --genomeFastaFiles /Users/tsm/Documents/Date/Genomes/M33/GRCm39.primary_assembly.genome.fa --sjdbGTFfile /Users/tsm/Documents/Date/Genomes/M33/gencode.vM33.primary_assembly.basic.annotation.gtf --sjdbOverhang 60
	./STAR --runThreadN 16 --runMode genomeGenerate --genomeDir /Users/tsm/Documents/Date/Genomes/M33/index --genomeFastaFiles /Users/tsm/Documents/Date/Genomes/M33/GRCm39.primary_assembly.genome.fa --sjdbGTFfile /Users/tsm/Documents/Date/Genomes/M33/gencode.vM33.primary_assembly.basic.annotation.gtf --sjdbOverhang 60
```