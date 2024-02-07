1. Run the following commands to set the paths:

```
export PATH=$PATH:/media/storageA/hani/software/;
https_proxy=$http_proxy;
HTTPS_PROXY=$HTTP_PROXY;
```

2. Define experiment name:
```
read -p "What is the sequencing project name? " experimentID
```

2. Run authentication to set up basespace cli:
```
basespace_cli_v2 auth
```
3. #Figure out what you want to download. "Project" = Fastq files, "Run" = bcl files. You want the ID's that it spits out. Names are useful too, as below.
basespace_cli_v2 list project
basespace_cli_v2 list runs

4. Make a directory for the sequencing experiment:
```
mkdir /media/storageC/tibby_aphrodite/seqData/$experimentID;
```

4. Download FastQs demultiplexed by basespace:
```
basespace_cli_v2 download project --id $experimentID -o /media/storageC/tibby_aphrodite/seqData/$experimentID;
unset experimentID;
```


```
export PATH=$PATH:/media/storageA/hani/software/;
https_proxy=$http_proxy;
HTTPS_PROXY=$HTTP_PROXY;
read -p "What is the sequencing project name? " experimentID;
basespace_cli_v2 auth;
basespace_cli_v2 list project;
basespace_cli_v2 list runs;
mkdir /media/storageC/tibby/seqData/$experimentID;
basespace_cli_v2 download project --id $experimentID -o /media/storageC/tibby/seqData/$experimentID;
unset experimentID;

```