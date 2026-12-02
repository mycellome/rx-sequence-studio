# Sequence Studio

A DNA record from GenBank or RefSeq — a virus, a plasmid, a phage, a mitochondrion, a bacterial genome — along its
bases: its genes and coding sequences, the sequence on both strands, its six-frame translation and open reading
frames, restriction sites and GC content, zoomable from the whole record to single bases.

**Open it: https://mycellome.github.io/rx-sequence-studio/**

- Type an accession (`NC_045512.2`, `J01749.1`) or words to search NCBI: an organism (`Mycoplasma genitalium`), a
  gene's symbol (`BRCA1`), or words in records' titles (`pBR322`, `phage lambda`).
- In the record shown, type bases (`21563-25384`, `1.5k-3k`), a feature (`S`, `bla`, `COX1`), a coding sequence's
  residues (`S:614`: their codons marked) or an enzyme (`EcoRI`).
- Drop a GenBank or FASTA file on the page to open it: it is read in your browser and sent nowhere.
- Zoom with the wheel, a pinch, − / + / Whole or a double-click; drag to pan. Click anything for its card; a coding
  sequence's card has its protein and a link to it in [Protein Studio](https://mycellome.github.io/rx-protein-studio/).
- The address keeps the record and the view: `?id=NC_045512.2#21563-25384`. It can name residues too:
  `?id=NM_000546.6#NP_000537.3:R175` opens TP53's mRNA at the codon of R175 — Protein Studio's cards link this way.

Everything is read or computed in the page: records come from NCBI's E-utilities, proteins' entries from UniProt,
both straight from your browser. There is no server.

This repository holds the built page only.

## Data

- [NCBI](https://www.ncbi.nlm.nih.gov/) GenBank and RefSeq records, read through NCBI's E-utilities. NCBI places no
  restrictions on the use or distribution of these data; some submitters may claim patent, copyright or other rights
  in their records.
- [UniProt](https://www.uniprot.org/) (CC BY 4.0), for a coding sequence's protein entry.

Part of [MyCellome](https://mycellome.github.io/).
