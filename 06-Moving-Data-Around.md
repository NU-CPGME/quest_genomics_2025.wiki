**February 2025**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)*  

---

### File browser

This is probably the most familiar way you can move files around between your computer or fsmresfiles and Quest. These browsers allow you to access and browse Quest's filesystem in a graphical fashion and allows you to drag and drop files or folders back and forth. This works pretty well in most cases.

Options:

<img src="images/cyberduck-icon-384.png" width="40"/>[Cyberduck](https://cyberduck.io/) (This one is pretty, but will ask you for money)

<img src="images/95988_filezilla_icon.png" width="40">[FileZilla](https://filezilla-project.org/) (This one is free)

### Rsync

This is my most-used function for moving data around between my computer, Quest, and fsmresfiles. One of its greatest strengths is its ability to pick up a transfer that was interrupted and its ability to detect differences between the source and destination so that only files not already at the destination will be transferred.

The general structure of the command is `rsync -a -L --progress [source] [destination]`

`-a`: The `a` stands for "archive". Provides a lot of settings in the background for maintaining dates and other file information when transferring

`-L`: Copies links. Adding this option will convert linked files (created using `ln -s`) at the source into the full file at the desitnation, but with the file at the destination will have the same name as the link on the source and not necessarily the original file name. 

`--progress`: Provides output on the progress of the transfer

You can use rsync to move files and directories on your own computer. If you want to transfer back and forth between a remote server (like Quest), you'll have to put your NetID (or other login if its not Quest), an ampersand (`@`) and the server address before the source or destination path and separate it with a colon `:`. For example: `abc123@quest.it.northwestern.edu:/path/to/directory/file.txt`

**Rsync examples:**

Transferring all reads files in a directory on your computer into a directory on Quest:

```
rsync -a -L --progress /home/reads/*.fastq.gz abc123@quest.it.northwestern.edu:"/projects/b1042/OzerLab/reads_test/"
```

Downloading all fasta files in directory on Quest into the current folder on your computer (i.e. a period `.` to indicate the current working directory from which you are running the `rsync` command):

```
rsync -a -L --progress abc123@quest.it.northwestern.edu:"/projects/b1042/OzerLab/results/*.fasta" .
```

Moving the entire directory from Quest to your computer:

```
rsync -a -L --progress <abc123@quest.it.northwestern.edu:"/projects/b1042/OzerLab/results" .
```

*NOTE FOR QUEST*: You cannot access an external server using rsync on Quest (or at least I haven't figured out how to do it). You should always run rync in a terminal on your own computer whether transferring to or from Quest.


### Onedrive

The more you can avoid Onedrive or SharePoint for storing or transferring data to and from Quest, the better. There are some options for uploading and downloading to your own computer like [rclone](https://rclone.org/), but it's far from straightforward or easy to navigate. You're probably best off downloading from OneDrive to your own computer and then using `rsync` or a server browser program like FileZilla or CyberDuck to transfer. 

### NCBI Genbank and SRA


For genome or gene sequence information, use [NCBI Datasets](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/command-line-tools/download-and-install/). Use a web browser to find sequence information on NCBI [Genomes](https://www.ncbi.nlm.nih.gov/home/genomes/), [Taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy), or other databases. 

### Genome download instructions (Genbank)

```
## Activate the datasets Conda environment
conda activate /projects/p30002/condaenvs/ncbi_datasets_env

## Download a single genome sequence with gene and protein sequences and annotations
datasets download genome accession GCF_000006765.1 --filename PAO1.zip --include genome,cds,protein,gbff
```

```
## Download all genome sequences for a species
datasets download genome taxon "Human respiratory syncytial virus" --filename RSV.zip
```


### Sequence read download instructions (SRA)

Online instructions here: [https://www.ncbi.nlm.nih.gov/sra/docs/sradownload/](https://www.ncbi.nlm.nih.gov/sra/docs/sradownload/)

First use a web browser to search [SRA](https://www.ncbi.nlm.nih.gov/sra) for run IDs. 

```
## Activate the Conda environment
conda activate /projects/p30002/condaenvs/sratools_env

## Get read sequences from one sequencing run:
prefetch SRR11192680
fasterq-dump SRR11192680
```

```
## Get read sequences from a list of run IDs
prefetch --option-file sra_list.txt
fasterq-dump SRR100332*
```

---

# [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.