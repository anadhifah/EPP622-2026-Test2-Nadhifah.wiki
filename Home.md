Name: Ainun Nadhifah 

Server: Sphinx

Repository URL: https://github.com/anadhifah/EPP622-2026-Test2-Nadhifah/wiki

## Setup

Log in to sphinx 
```bash
ssh <username>@sphinx.ag.utk.edu
```
Navigate to project directory
```bash
cd /lustre/isaac24/proj/UTK0505/anadhif1/
```
Create a folder to hold test 2 and work on this directory
```bash
mkdir test2
cd test2
```
Create a folder for raw_data and work on this directory
```bash
mkdir raw_data_test2
cd raw_data_test2
```
Copy the files for test2 into your raw_data_test2 folder.

```bash
# create bash script import_data
nano import_data.sh
# bash script
for file in /lustre/isaac24/proj/UTK0505/test2/reads/*fastq.gz
do
	echo $file
	cp $file .
done
# save file using Ctrl + O + Enter
# exit using Ctrl + X
# run bash script import_data.sh
bash import_data.sh
```

[[Step 1: Quality Control (FastQC + MultiQC)]]