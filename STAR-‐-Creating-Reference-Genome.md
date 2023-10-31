1. Set the desired overhang length:
```overhang_length=100;```
1. Change directory to desired output location, e.g.:
```
cd /Users/tsm/Documents/Date/Genomes/M33;
```
2. Make 'index' directory
```
mkdir index_overhang$overhang_length
```
3. Generate reference genome
```
/Users/tsm/STAR-2.7.11a/source/STAR --runThreadN 16 --runMode genomeGenerate --genomeDir $(pwd)/index_overhang$overhang_length/ --genomeFastaFiles GRCm39.primary_assembly.genome.fa --sjdbGTFfile gencode.vM33.primary_assembly.basic.annotation.gtf --sjdbOverhang $overhang_length --limitGenomeGenerateRAM 46262474337;
```
4. Clear the overhang length variable.
```
unset overhang_length;
```

Altogether:
```
overhang_length=60;
cd /Users/tsm/Documents/Date/Genomes/M33;
mkdir index_overhang$overhang_length;
/Users/tsm/STAR-2.7.11a/source/STAR --runThreadN 16 --runMode genomeGenerate --genomeDir $(pwd)/index_overhang$overhang_length/ --genomeFastaFiles GRCm39.primary_assembly.genome.fa --sjdbGTFfile gencode.vM33.primary_assembly.basic.annotation.gtf --sjdbOverhang $overhang_length;
unset overhang_length;
```

```
overhang_length=60;
cd /Users/TSM_MS/Documents/Date_MS/Genomes/mm10_ORs;
mkdir index_overhang$overhang_length;
/Users/TSM_MS/STAR-2.7.11a/source/STAR --runThreadN 16 --runMode genomeGenerate --genomeDir $(pwd)/index_overhang$overhang_length/ --genomeFastaFiles IS_merged_CodingTranscriptsHS_transcripts_egfp_tdtom_lacz.fasta --sjdbGTFfile IS_merged_CodingTranscriptsHS.gtf --sjdbOverhang $overhang_length --limitGenomeGenerateRAM 46262474337;;
unset overhang_length;
```