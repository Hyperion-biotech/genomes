![Genomes banner](assets/banner.webp)

# Genomes

An atlas of genomes, collected by Jimmy Huygen: eight classic model
organisms, plus five carnivorous plants — a group where genome size and
gene count tell a surprising story. Sizes are haploid (1C) unless stated;
gene counts are protein-coding genes from the reference annotation and can
differ between assemblies.

## Model organisms

| Organism | Genome size | Chromosomes | Protein-coding genes | GC | Reference / resource |
|---|---|---|---|---|---|
| *Escherichia coli* K-12 MG1655 | 4.64 Mb | 1 circular | ~4,300 | 50.8% | [EcoCyc](https://ecocyc.org/) · [NCBI](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000005845.2/) |
| *Saccharomyces cerevisiae* (budding yeast) | 12.1 Mb | 16 | ~6,000 | 38.3% | [SGD](https://www.yeastgenome.org/) |
| *Caenorhabditis elegans* (nematode) | ~100 Mb | 6 (5 autosomes + X) | ~20,000 | 35.4% | [WormBase](https://wormbase.org/) |
| *Drosophila melanogaster* (fruit fly) | ~180 Mb (euchromatin ~120 Mb) | 4 pairs | ~14,000 | 42% | [FlyBase](https://flybase.org/) |
| *Arabidopsis thaliana* (thale cress) | ~135 Mb | 5 | ~27,000 | 36% | [TAIR](https://www.arabidopsis.org/) |
| *Danio rerio* (zebrafish) | ~1.7 Gb | 25 | ~26,000 | 36.7% | [ZFIN](https://zfin.org/) · [Ensembl](https://www.ensembl.org/Danio_rerio) |
| *Mus musculus* (mouse) | ~2.7 Gb | 20 (19 autosomes + X/Y) | ~22,000 | 42% | [MGI](https://www.informatics.jax.org/) · [Ensembl](https://www.ensembl.org/Mus_musculus) |
| *Homo sapiens* (human) | ~3.2 Gb | 23 pairs | ~20,000 | 41% | [Ensembl](https://www.ensembl.org/Homo_sapiens) · [NCBI](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000001405.40/) |

Things worth noticing:

- A human has about the same number of protein-coding genes as a worm
  (~20,000). Complexity comes from regulation and splicing, not gene count.
- The zebrafish genome (~1.7 Gb) is more than half the human genome, partly
  because of the teleost whole-genome duplication.
- Yeast packs ~6,000 genes into 12 Mb — one gene per ~2 kb, far denser than
  any animal genome here.

## Carnivorous plants

Carnivory evolved independently several times, and the genomes show it:
some are compact, others are enormous and repeat-filled. Trap type and
order differ per lineage.

| Plant | Trap | Genome size | Protein-coding genes | Notes / resource |
|---|---|---|---|---|
| *Drosera capensis* (Cape sundew) | Flypaper (sticky tentacles) | ~264 Mb assembly | ~27,600 | First Caryophyllales carnivore sequenced (2016); [NCBI](https://www.ncbi.nlm.nih.gov/datasets/genome/?taxon=4366) |
| *Cephalotus follicularis* (Albany pitcher plant) | Pitfall pitcher | ~2.1 Gb estimated (1.61 Gb assembly) | 36,503 | 76% LTR retrotransposons; makes both pitcher and flat leaves; [Nature Ecol. Evol. 2017](https://www.nature.com/articles/s41559-016-0059) |
| *Dionaea muscipula* (Venus flytrap) | Snap trap | ~3.2 Gb | ~21,000 in the 2020 draft (newer chromosome-scale assembly ~38,900) | Tetraploid origin; genome almost as large as the human one; [Curr. Biol. 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7308799/) |
| *Sarracenia purpurea* (purple pitcher plant) | Pitfall pitcher | 3.41 Gb chromosome-scale assembly | 52,067 gene models | Largest carnivorous-plant genome sequenced so far (2026), first from Ericales; [The Plant Genome 2026](https://pmc.ncbi.nlm.nih.gov/articles/PMC13009706/) |
| *Darlingtonia californica* (cobra lily) | Pitfall pitcher (hooded) | ~404 Mb scaffold assembly ([GCA_032270445.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_032270445.1/)) | No annotation | Monotypic genus, 2n = 30; fragmented short-read draft, scaffold N50 ~5.5 kb; [readable summary](darlingtonia-californica/README.md) |
| *Utricularia gibba* (humped bladderwort) | Bladder trap (suction) | ~82 Mb | ~28,500 | One of the smallest plant genomes; first carnivore sequenced (2013); [folder](utricularia-gibba/README.md) |
| *Drosophyllum lusitanicum* (Portuguese sundew) | Flypaper | ~10.4 Gb (1C, flow cytometry) | — | Largest carnivore genome measured; **not yet sequenced**, transcriptome only; [folder](drosophyllum-lusitanicum/README.md) |

Things worth noticing:

- *Sarracenia purpurea* (3.41 Gb) has a **larger genome than a human**, and
  more than twice as many gene models — the result of ancient
  whole-genome duplications (paleopolyploidy).
- The Venus flytrap genome is also human-sized (~3.2 Gb) but repeat-rich:
  the 2020 draft assembled only ~1.5 Gb of it.
- *Drosera capensis* shows the opposite strategy: a compact ~264 Mb genome,
  yet still ~27,600 genes.
- Digestive-enzyme genes (chitinases, RNase T2, purple acid phosphatases)
  were repeatedly co-opted from stress/defense genes in each lineage —
  convergent evolution written in DNA.

## Record holder

![Genome sizes on a logarithmic scale, from Utricularia gibba (82 Mb) to Tmesipteris truncata (160.45 Gb)](assets/genome-scale.png)

| Plant | Genome size | Note |
|---|---|---|
| *Viscum album* (European mistletoe) | **94.26 Gb** | Largest genome ever sequenced and assembled at chromosome scale (Guinness World Records, Dec 2026), >30× human, ~60 m DNA per cell, genes only ~0.03%; [folder](viscum-album/README.md) |
| *Tmesipteris truncata* (fork fern, syn. *T. oblanceolata*) | **160.45 Gb** (measured, not assembled) | Future record holder: largest known eukaryotic genome (2024), >50× human, >100 m DNA per cell; [folder](tmesipteris-truncata/README.md) |

## Folders per genome

Each genome has its own folder with a readable summary and links to the
best available sequence:

- [Escherichia coli K-12](escherichia-coli-k12/README.md) ·
  [Saccharomyces cerevisiae](saccharomyces-cerevisiae/README.md) ·
  [Caenorhabditis elegans](caenorhabditis-elegans/README.md) ·
  [Drosophila melanogaster](drosophila-melanogaster/README.md) ·
  [Arabidopsis thaliana](arabidopsis-thaliana/README.md) ·
  [Danio rerio](danio-rerio/README.md) ·
  [Mus musculus](mus-musculus/README.md) ·
  [Homo sapiens](homo-sapiens/README.md)
- Carnivorous plants: [Drosera capensis](drosera-capensis/README.md) ·
  [Cephalotus follicularis](cephalotus-follicularis/README.md) ·
  [Dionaea muscipula](dionaea-muscipula/README.md) ·
  [Sarracenia purpurea](sarracenia-purpurea/README.md) ·
  [Darlingtonia californica](darlingtonia-californica/README.md) ·
  [Utricularia gibba](utricularia-gibba/README.md) ·
  [Drosophyllum lusitanicum](drosophyllum-lusitanicum/README.md)
- Record holders: [Viscum album](viscum-album/README.md) ·
  [Tmesipteris truncata](tmesipteris-truncata/README.md) (future)
- Special cases: [Sierra Mixe corn](sierra-mixe-corn/README.md) — maize
  landrace whose aerial-root mucilage hosts nitrogen-fixing bacteria
  (29–82% of its nitrogen from the air) ·
  [Sorghum bicolor](sorghum-bicolor/README.md) — second cereal with the
  same mucilage trick (~40% of its nitrogen from the air)

## Special cases: two ways to get nitrogen

Most plants take up nitrogen from the soil. Two entries in this atlas
solve the same problem in opposite ways — and both outsource part of
the work to microbes.

| | Sierra Mixe corn & sorghum | Carnivorous plants in this atlas |
|---|---|---|
| Problem | Nitrogen-depleted soil (Oaxaca, Mexico; sorghum fields) | Nutrient-poor, often acidic or aquatic habitats |
| Strategy | Farm nitrogen-fixing bacteria | Trap and digest prey |
| How | Aerial roots secrete a sugar-rich mucilage that houses diazotrophic bacteria; their nitrogenase turns atmospheric N₂ into usable nitrogen | Bladder traps (*Utricularia gibba*), snap traps (*Dionaea muscipula*), pitfall traps (*Sarracenia*, *Darlingtonia*, *Cephalotus*) and sticky traps (*Drosera*) capture prey for nitrogen and phosphorus |
| Microbes | The mucilage microbiome does the fixing — the interesting DNA is partly in the bacteria, not only in the plant (maize ~2.3 Gb, sorghum ~730 Mb, both 10 chromosomes) | The trap microbiome helps break down prey and scavenge nutrients; *U. gibba* does this with a genome of only ~82 Mb and no true roots |
| Payoff | Sierra Mixe: 29–82% of nitrogen from the air (5 years of field experiments); sorghum: ~40% | A nitrogen and phosphorus supplement where the soil or water provides almost none |

One farms bacteria in slime, the other hunts. Same shortage, opposite
answers.

Sources: Van Deynze et al. (2018), *PLOS Biology* 16(8): e2006352 ·
Venado et al. (2025), *PLOS Biology* 23(3): e3003037 ·
Ibarra-Laclette et al. (2013), *Nature* 498: 94–98.

## How to use this atlas

- Compare genome size with gene count before assuming "bigger = more
  complex" — repeat content and ploidy explain most of the differences.
- For qPCR or primer work, always pull the current reference assembly from
  NCBI Datasets or Ensembl; the numbers above are orientation values.

---

*Educational summary. Genome sizes and gene counts depend on assembly and
annotation version; check the linked resource for the current values.*
