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
/Users/tsm/STAR-2.7.11a/source/STAR --runThreadN 16 --runMode genomeGenerate --genomeDir $(pwd)/index_overhang100 -genomeFastaFiles GRCm39.primary_assembly.genome.fa --sjdbGTFfile gencode.vM33.primary_assembly.basic.annotation.gtf --sjdbOverhang 100
```

Altogether:
```
overhang_length=100;
cd /Users/tsm/Documents/Date/Genomes/M33;
mkdir index_overhang$overhang_length;
sudo /Users/tsm/STAR-2.7.11a/source/STAR --runThreadN 16 --runMode genomeGenerate --genomeDir $(pwd)/index_overhang$overhang_length -genomeFastaFiles GRCm39.primary_assembly.genome.fa --sjdbGTFfile gencode.vM33.primary_assembly.basic.annotation.gtf --sjdbOverhang $overhang_length;
```