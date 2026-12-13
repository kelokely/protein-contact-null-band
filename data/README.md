# Column notes

Files ending in `.csv` use commas and files ending in `.tsv` use tabs. The first line has the column names. A blank or
a dash means that a value was not recorded or does not apply. The files are UTF-8; if Å looks garbled in Excel, import
the file as text and choose UTF-8.

Files 1 to 5 write the contact rules as `C-alpha 8 A` and `heavy atom 4.5 A`. The other files write `Å`.

## Columns that come up often

| Column | Meaning |
|---|---|
| matched residues | Residues present in both structures; only these are compared |
| switched contacts y | Residue pairs in contact in only one of the two structures |
| exposure E | Residue pairs within 1 Å of the cutoff in either structure |
| worse resolution | The higher of the two resolution values, in Å |
| different studies s | 1 if the primary citations differ or an entry has none, otherwise 0 |
| expected count mu | Switched contacts expected with no change of state |
| score | y divided by mu |
| flag, flagged | 1 if the score is above the band |
| region, hinge, site | Counts for part of the protein: every residue pair with at least one residue in that part |
| Poisson reference | Chance of a flag if y were a Poisson count with mean mu |

## Names of the sets

| Name in the files | What it is |
|---|---|
| development | The 34 proteins used in the fit (file 4) and the 110 known changes (file 3) |
| first held-out set | The 18 test proteins (file 1) |
| broad set, multi-study set | The 100 and the 10 further proteins (file 5) |
| chemistry set | The 100 ligand pairs (files 10 and 22) |
| chain copies | Copies of the same chain in one crystal |
| fragment campaign | Many crystals of one protein from a fragment screen |

Names often end in `seen` or `new`. We had already read results for a `seen` set when we put the later sets together.
A `new` set was defined before any of its members was scored.

The domain movements come from the DynDom database, and the hinge is the set of residues that DynDom lists as hinge
residues. The rank of a movement is its place in a fixed, arbitrary order. File 2 has ranks 1 to 101 without rank 61,
which could not be scored.

## Notes on single files

**3.** The region is the part of the protein known to change. The protein name is given where our source had one; use
the UniProt accession to identify the protein. The band comes from a fit without the protein only where `also a
development protein` is yes. The other rows have the standard band.

**4.** Both contact rules are on the same row. Each expected count and band comes from a fit without that protein.

**5.** The last columns give the CATH class and superfamilies, Pfam families, EC numbers, and whether the protein is
related to a development protein, meaning that they share a CATH superfamily or a Pfam family.

**6.** A case has one row for each property (`label`) and the group it falls in (`value`). If the group differs between
the two contact rules, the case has two rows, each with the columns of the other rule left blank. The region columns
apply to the development cases and the hinge columns to the domain movements.

**7.** `overlap` is yes when the protein is related to a development protein. `check or stop reason` says why two of the
cases could not be scored. `accession read as metadata before scoring` and `shared entry` mark the few cases whose
protein or PDB entry also came up elsewhere in the study.

**8.** Each row is two copies of a chain in one crystal. The columns give the refinement program, the type of restraint
between the copies, and their deviation in Å, where the PDB file records them. Several deviations in one cell are all
the values listed for that entry.

**9.** 1 means that the measure flagged the movement and 0 that it did not. `the calibration` is the score used in the
article. DPI is the diffraction precision index; a dash means that it could not be calculated for one of the entries.
Note S5 describes all the measures.

**10.** `1 of 1` means flagged and `0 of 1` not flagged. A distal patch is a group of neighboring residues at least 15 Å
from the ligand, with up to as many residues as the site and an exposure within 20% of it. The primary patch is the
closest match. A control is a pair of crystals without the ligand difference, scored at the same residues. The site size
classes 2, 5, 10, 20 and 34 stand for sites of 1 to 3, 4 to 7, 8 to 14, 15 to 26, and 27 or more residues. Six pairs
marked `reserve` replaced pairs that could not be used. The chains are in file 22.

**11.** `table` is the supporting table, `list` is the kind of list, `member` is the entry, pair or case, and `detail`
gives the reason where there is one. Members listed as `not flagged in the hinge`, `development-homolog overlap` or `EC
difference` were scored and are listed for reference. CONTEXT means that the two chains have different molecules around
them, and MAP that the residue numbering of a chain could not be matched. Note S4 describes the numbered checks.

**12 to 21.** Each row is one value behind a supporting table. `part` is the section of the table, and `row` and
`column` are its labels. Files 14 to 16 also have rows for a whole set at one window size. Where a cell reads `- (n 0)`,
no rate is given and n is the size of the group.

| File | Rows | Table |
|---|--:|---|
| 12 | 794 | S4 |
| 13 | 996 | S8 |
| 14 | 5,378 | S10 |
| 15 | 920 | S11 |
| 16 | 12,676 | S12 |
| 17 | 560 | S13 |
| 18 | 40 | S14 |
| 19 | 100 | S15 |
| 20 | 42 | S16 |
| 21 | 348 | S17 |

**22.** Ligands are written as PDB component, number of heavy atoms and name, for example
`TYD:25=THYMIDINE-5'-DIPHOSPHATE`.

**23.** Only contacts in the scored region (the changed part, the hinge or the ligand site) are listed. `numbering` says
whether the residue numbers follow UniProt or the PDB file. The distance is between C-alpha atoms or between the closest
heavy atoms, depending on the contact rule. A dash means that the two residues are more than 1 Å beyond the cutoff.

**24.** The free PTP1B entry 6B8X has its WPD loop (residues 174 to 186) in two positions, A (closed) and B (open).
`as read` takes every atom at its highest occupancy, which gives the open loop. `loop at conformer A` or `B` sets only
the loop, and `all alternates at conformer A` or `B` sets every residue that has alternates. These are compared with the
inhibitor complex 6B8Z. The two loop positions are also compared with each other, and they and 6B8Z with 1SUG (closed)
and 1T49 (open).

**25.** The domain movements of file 7 and pairs of chain copies from the crystals of files 5 and 10. For one set,
contact rule and region, the Poisson references add up to the expected number of flags in brackets in Table S20.
