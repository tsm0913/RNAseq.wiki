1. Align with STAR
```
/Users/tsm/STAR-2.7.11a/source/STAR --genomeDir /Users/tsm/Documents/Date/Genomes/M33/index --runThreadN 16 -- readFilesIn TSM_LB01_082_9394A3_HPCL_20230928_S16_L001_R1_001.fastq.gz TSM_LB01_082_9394A3_HPCL_20230928_S16_L001_R2_001.fastq.gz --readFilesCommand gunzip -c --outFileNamePrefix Outputs_STAR/STAR_9394A3_HPCL_20230928
```

```
datestr=$(date +"%Y_%m%d");
for f in */; do
cd $(pwd)/$f;
echo *(.);
cd $(pwd)/..;
done;
unset datestr;
```