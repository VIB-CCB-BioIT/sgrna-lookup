# sgRNA lookup

A knockout-guide database for SpCas9 (NGG PAM) and a single-file web page to search it.

**Search page:** https://vib-ccb-bioit.github.io/sgrna-lookup/

> **The page is public; the data is not.** The search page and documentation are open to everyone. The data files are shared with members of the center through the team drive, not through GitHub. Do not redistribute them outside the center.

## What it is

Every 20-nt protospacer that falls in the coding sequence of a curated RefSeq (`NM_`) transcript is enumerated and annotated:

| Genome | Guides | Genes |
|---|---|---|
| Human (hg38) | 5,114,982 | 20,606 |
| Mouse (mm10) | 4,970,050 | 22,491 |

Nothing is pre-filtered: poor guides are present and labelled, so you can see what you are rejecting.

Each guide carries, where it could be determined:

- **where it cuts**: genomic locus, exon, residue, position through the protein;
- **what it cuts**: which of the gene's transcripts, and which are missed;
- **what it hits besides the target**: other cut sites genome-wide, CFD specificity, mismatch counts at 1-3 mismatches, and the names of other genes whose coding sequence is hit;
- **the protein context**: conserved domain at the cut (NCBI CD-Search), UniProt features, Pfam;
- **cloning checks** for the center's vector: internal BsmBI site, poly-T runs;
- **predicted activity**: VBC score and Rule Set 3, computed for the Chen2013 tracrRNA that matches our scaffold;
- **prior use**: membership of published libraries (Avana, Brunello, GeCKOv2, KY, Jacquere; Brie, Asiago, Julianna, Bassik for mouse) and, for human, DepMap outcome summaries;
- **common human variants** in the protospacer or PAM (dbSNP 157), which would destroy cutting in a donor carrying them.

The column-by-column description is the [column legend](https://vib-ccb-bioit.github.io/sgrna-lookup/docs/COLUMN_LEGEND_v2.9.html).

## Get the data

The data files are about 1 GB in total and are **not in this repository**. They are on the center's shared drive and are available to members of the center only. If you are a member and cannot open the link, ask in the Teams channel.

**[Download folder (v2.9)](https://kuleuven.sharepoint.com/:f:/r/sites/T0008808/Shared%20Documents/General/sgRNA_database?d=wa6115ecb293a4f00bc83dfda0c7c026c&csf=1&web=1&e=9hQ6iy)**

| File | Size | Contents |
|---|---|---|
| `lk_all_hg38_v2.9.parquet` | 558 MB | human guides |
| `lk_all_mm10_v2.9.parquet` | 516 MB | mouse guides |
| `sgrna_lookup_v2.9.html` | 96 KB | offline copy of the search page (same as the website) |

Tips:
- In Teams or SharePoint, click **Sync** so the folder appears on your computer, then right-click the parquet files and choose **Always keep on this device**. The page needs real local files, not online-only ones.
- Copy the files to your own disk if the network drive is slow.
- Verify a download with the checksums in [`data/CHECKSUMS.sha256`](data/CHECKSUMS.sha256):
  ```bash
  shasum -a 256 -c CHECKSUMS.sha256
  ```
  Run this in the folder that holds the parquet files.

## How it works

The page is one HTML file with the parquet reader built in. **It runs entirely in your browser: no install, no server, and your gene list never leaves your machine.** You open the page, point it at a data file on your own disk, and the search runs locally. The human file indexes in about a second, and a gene search returns in well under a second.

Guides are ranked **within each gene**, not across genes. A guide is rankable if it cuts a single site in the genome and has a VBC score (87.0% of human, 85.5% of mouse guides). Ranked guides are ordered by the fraction of the gene's transcripts they cut, then by predicted activity. Rank 1 cuts every annotated transcript in 17,612 of 18,735 human genes (94.0%) and 19,233 of 20,143 mouse genes (95.5%). An empty rank means multi-site, unscored, or both, never "worst".

## How to use it

1. **Open** the [search page](https://vib-ccb-bioit.github.io/sgrna-lookup/), or the offline copy `sgrna_lookup_v2.9.html` (double-click it).
2. **Load a data file**: `lk_all_hg38_v2.9.parquet` for human or `lk_all_mm10_v2.9.parquet` for mouse. It stays on your computer.
3. **Search** one of four ways:
   - gene symbols, comma or space separated (aliases and older names resolve);
   - a gene list from a text file, one symbol per line;
   - top *N* ranked guides per gene for a whole list at once, the quickest way to a library design;
   - guide sequences, 20 or 23 nt, either strand, to look up guides you already have.
4. **Read the result.** Fourteen columns are shown by default. The chips above the table add whole groups of extra columns; "everything" turns them all on. The protein map under the table shows the gene's domain architecture with a tick for every guide in view. Click a row to highlight its cut site on the map, or click the map to find the row.
5. **Download CSV** exports every column the loaded file carries for the guides currently in view, whatever is on screen. The column legend documents them.

## Before you order

- An **empty cell means not assessed, not zero.** Filtering on `= 0` and on blank selects different guides for different reasons; the column legend says which is which for every column.
- Everything is computed against the **reference genome**. A guide that is unique in hg38 may not be unique in your cell line, and common variants are flagged only for human.
- Activity scores are predictions. The ranking was validated against DepMap in human; for mouse there is no equivalent screen set, so mouse ranks rest on the same rule without independent confirmation.
- Off-target information is **counts and gene names, not alignments.** For a guide you are committing to, confirm the sites you care about directly.

## What is in this repository

| Path | Contents |
|---|---|
| `index.html` | The search page, published with GitHub Pages |
| `docs/COLUMN_LEGEND_v2.9.html` | Description of every column |
| `docs/README_sgRNA_lookup_v2.9.pdf` | The original user guide |
| `data/CHECKSUMS.sha256` | SHA-256 checksums of the data files |
| `CHANGELOG.md` | What changed in each version |
| `CITATION.cff` | How to cite this resource |

## Versions

Each data version lives in its own folder on the drive (`v2.9/`, `v2.10/`, ...). Old versions are never overwritten. See [`CHANGELOG.md`](CHANGELOG.md).

## Contact

Maintainer: Claudia Tonelli. Questions about a specific guide or column: ask in the Teams channel.
