# Data Retrieval

Curated biological sequence, 3D structure, and protein annotation datasets retrieved from four major public databases. For this module, **20 entries** (5 per database) were collected across a 5-gene Parkinson's disease panel (*SNCA*, *PARK7*, *PRKN*, *PINK1*, and *LRRK2*).

## Databases

| Database | Folder | Entries | Accessions / IDs | Files per Entry |
| :--- | :--- | :--- | :--- | :--- |
| NCBI Nucleotide | [`Nucleotide-Sequences/`](NCBI-Data-Retrieval/Nucleotide-Sequences/) | 5 | `NM_000345.4`, `NM_007262.5`, `NM_004562.3`, `NM_032409.3`, `NM_198578.4` | `.fasta`, `.gb`, `README.md` |
| NCBI Protein | [`Protein-Sequences/`](NCBI-Data-Retrieval/Protein-Sequences/) | 5 | `NP_000336.1`, `NP_009193.2`, `NP_004553.2`, `NP_115785.1`, `NP_940980.4` | `.fasta`, `.gp`, `README.md` |
| RCSB PDB | [`PDB-Data-Retrieval/`](PDB-Data-Retrieval/) | 5 | `6SSX`, `1P5F`, `5C1Z`, `9KMR`, `7LI4` | `.pdb`, `.cif`, `.fasta`, `.jpeg`, validation `.pdf`, `README.md` |
| UniProtKB/Swiss-Prot | [`UniProt-Data-Retrieval/`](UniProt-Data-Retrieval/) | 5 | `P37840`, `Q99497`, `O60260`, `Q9BXM7`, `Q5S007` | `.fasta`, `.txt`, `.xml`, `README.md` |

## Gene Panel Mapping

| Gene | Nucleotide (RefSeq mRNA) | Protein (RefSeq) | PDB Structure | UniProt (Swiss-Prot) |
| :--- | :--- | :--- | :--- | :--- |
| *SNCA* | `NM_000345.4` | `NP_000336.1` | `6SSX` | `P37840` |
| *PARK7* | `NM_007262.5` | `NP_009193.2` | `1P5F` | `Q99497` |
| *PRKN* | `NM_004562.3` | `NP_004553.2` | `5C1Z` | `O60260` |
| *PINK1* | `NM_032409.3` | `NP_115785.1` | `9KMR` | `Q9BXM7` |
| *LRRK2* | `NM_198578.4` | `NP_940980.4` | `7LI4` | `Q5S007` |
