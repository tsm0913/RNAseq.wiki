1. Align with STAR
```
/Users/tsm/STAR-2.7.11a/source/STAR --genomeDir /Users/tsm/Documents/Date/Genomes/M33/index --runThreadN 16 -- readFilesIn TSM_LB01_082_9394A3_HPCL_20230928_S16_L001_R1_001.fastq.gz TSM_LB01_082_9394A3_HPCL_20230928_S16_L001_R2_001.fastq.gz --readFilesCommand gunzip -c --outFileNamePrefix Outputs_STAR/STAR_9394A3_HPCL_20230928
```

1. Change directory to that containing the gunzipped fastq files.
```
cd 
```
2. Set the index file parameter and other run-specific variables.
```
overhang_length=60;
datestr=$(date +"%Y_%m%d");
```

3. Run STAR recursively for all of the fastqs from the sequencing run.
```
for f in */; do
cd $(pwd)/$f;
/Users/TSM_MS/STAR-2.7.11a/source/STAR --genomeDir /Users/TSM_MS/Documents/Date_MS/Genomes/M33/index_overhang$overhang_length --runThreadN 16 -- readFilesIn *(.) --readFilesCommand gunzip -c --outFileNamePrefix Outputs_STAR_$datestr/;
echo *(.);
cd $(pwd)/..;
done;
unset datestr;
unset overhang_length;
```
OR
```
for f in */; do
cd $(pwd)/$f;
/Users/TSM_MS/STAR-2.7.11a/source/STAR --genomeDir /Users/TSM_MS/Documents/Date_MS/Genomes/M33/index_overhang$overhang_length --runThreadN 16 -- readFilesIn *(.) --readFilesCommand gunzip -c --outFileNamePrefix Outputs_STAR_$datestr/;
echo *(.);
cd $(pwd)/..;
done;
unset datestr;
unset overhang_length;
```



ALL IN ALL
```
overhang_length=60;
datestr=$(date +"%Y_%m%d");
for f in */; do
cd $(pwd)/$f;
/Users/TSM_MS/STAR-2.7.11a/source/STAR --genomeDir /Users/TSM_MS/Documents/Date_MS/Genomes/M33/index_overhang$overhang_length --runThreadN 16 -- readFilesIn *(.) --readFilesCommand gunzip -c --outFileNamePrefix Outputs_STAR_$datestr/;
echo *(.);
cd $(pwd)/..;
done;
unset datestr;
unset overhang_length;
```
