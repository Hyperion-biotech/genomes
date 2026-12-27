# Darlingtonia californica — genome assembly

Readable summary of the NCBI genome download for the cobra lily
(*Darlingtonia californica*), the hooded pitfall pitcher plant from
California and Oregon.

## The assembly at a glance

| Property | Value |
|---|---|
| Assembly accession | [GCA_032270445.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_032270445.1/) |
| Assembly name | ASM3227044v1 |
| Status | Current, reference genome (GenBank) |
| Assembly level | Scaffold (haploid) |
| Total sequence length | 404,104,574 bp (~404 Mb) |
| Ungapped length | 402,900,978 bp |
| GC content | 34% |
| Scaffolds | 143,066 (scaffold N50: 5,514 bp) |
| Contigs | 156,718 (contig N50: 4,478 bp) |
| Genome coverage | 80× |
| Sequencing technology | Illumina |
| Assembly method | SPAdes (2023) |
| Submitter | Iridian Genomes |
| Release date | 2023-10-02 |
| BioProject | [PRJNA981539](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA981539) |
| BioSample | SAMN35677701 (leaf tissue, isolate IRGN 5IRMLUO2HR, USA, 2023) |
| WGS project | JAUBWS01 |
| Gene annotation | None — no gene count in this assembly |

## What the download contains

The NCBI Datasets zip unpacks to:

```
ncbi_dataset/
  data/
    GCA_032270445.1/
      GCA_032270445.1_ASM3227044v1_genomic.fna   <- the genome itself (~424 MB)
    assembly_data_report.jsonl                   <- assembly statistics
    data_summary.tsv                             <- one-line summary table
    dataset_catalog.json
README.md
md5sum.txt
```

## How to read the .fna file

`genomic.fna` is a **FASTA** file: plain text, but 424 MB of it. Each
scaffold starts with a header line beginning with `>`, followed by lines of
DNA letters (A, C, G, T, and N for unknown bases). Schematically:

```
>JAUBWS010000001.1 Darlingtonia californica isolate IRGN 5IRMLUO2HR ...
ACGTACGTACGT... (thousands of bases)
>JAUBWS010000002.1 ...
TTTTGGGGCCCC...
```

That is why it looks unreadable: it is 143,066 scaffolds of raw sequence,
not a document. A normal text editor will struggle with 424 MB; tools made
for this are e.g. [seqkit](https://bioinf.shenwei.me/seqkit/) (`seqkit stats`,
`seqkit grep`), BLAST against the assembly
([NCBI BLAST for GCA_032270445.1](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastSearch&PROG_DEF=blastn&BLAST_SPEC=GDH_GCA_032270445.1)),
or loading it in a genome browser.

## Why the raw genome is not in this repo

GitHub refuses files over 100 MB, and genome assemblies do not belong in a
git repository anyway — they live in NCBI/ENA under their accession. This
page is the readable layer: what the assembly is, how big, how fragmented,
and where to get the real data:

- Download: [NCBI Datasets — GCA_032270445.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_032270445.1/)
- WGS contigs: https://www.ncbi.nlm.nih.gov/Traces/wgs/JAUBWS01

## Honest quality note

This is a fragmented short-read draft: scaffold N50 is only ~5.5 kb and
there is no gene annotation. Compare *Sarracenia purpurea* in the
[main atlas](../README.md): 3.41 Gb, chromosome-scale, 52,067 gene models.
*Darlingtonia* is sequenced, but far from finished — most of the genome
(especially repeats) is missing or in small pieces.
