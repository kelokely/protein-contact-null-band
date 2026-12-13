# Protein contact null band

Data for the article "A measured null band for protein contact changes in ligand binding and domain movement".

Manal A. Nael, Laxman M. Alakonda and Khaled M. Elokely, Division of Pharmaceutical Sciences, School of Pharmacy,
University of Wyoming

Two crystal structures of the same protein rarely show exactly the same residue contacts, even when the protein is in
the same state. We counted how many contacts differ between such pairs and turned the result into a reference, the
null band. Contact changes on ligand binding or domain movement can then be read against it.

This repository has the pairs we compared, with their contact counts and scores. The files are Supplementary Data 1 to
25 of the article, and the methods are in Notes S1 to S5 of its Supporting Information. Coordinates are not included;
every structure can be downloaded from the [Protein Data Bank](https://www.rcsb.org) with the IDs in the tables.

## Files

The tables are in `data/` and keep their numbers from the article. Files 1, 2, 3 and 5 have two rows per pair, one for
each contact rule. File 22 has four, for the ligand site and the whole chain. The columns are explained in
[data/README.md](data/README.md).

**Two structures, same state**

| File | Rows | What is in it |
|---|--:|---|
| 1 | 3,612 | 1,806 test pairs from 18 proteins |
| 4 | 121,071 | Pairs from the 34 proteins used to fit the calibration |
| 5 | 260 | Pairs from 100 more proteins, and from 10 proteins crystallized in more than one study |
| 8 | 110 | Pairs of copies of a chain in one crystal, and how the crystals were refined |

**Known changes**

| File | Rows | What is in it |
|---|--:|---|
| 2 | 200 | The first 100 domain movements |
| 3 | 220 | The 110 known changes used in development |
| 6 | 2,501 | Results for files 2 and 3 by protein class, size and other properties |
| 7 | 463 | The later domain movements (ranks 102 to 464) and those below 10° |
| 9 | 561 | Domain movements judged with each of the measures we compared |

**Ligand sites**

| File | Rows | What is in it |
|---|--:|---|
| 10 | 100 | One row per ligand pair: the site, distant patches, the whole chain and controls |
| 22 | 400 | Counts and scores of the 100 pairs, with ligand names |
| 23 | 1,310 | Contacts that differ in the examples named in the article, residue by residue |
| 24 | 46 | PTP1B, with each loop position of the free enzyme |

**Behind the supporting tables**

| File | Rows | What is in it |
|---|--:|---|
| 11 | 3,924 | What was left out or could not be scored, and why, with a few other lists |
| 12 to 21 | 21,854 | Values by protein, case, site or window size behind Tables S4, S8 and S10 to S17 |
| 25 | 3,054 | Expected flags for the pairs of Table S20 that are not in the other files |

## How the score works

For each pair we count *y*, the residue pairs in contact in only one of the two structures, and *E*, the residue pairs
whose distance is within 1 Å of the cutoff in either structure. Only residues present in both structures are used, and
neighbors in the sequence are included. The expected count is

    mu = E * exp(b0 + b1*r + b2*s)

where *r* is the worse resolution of the two structures in Å, and *s* is 1 if they come from different studies and 0 if
not. The score is *y*/mu. The band is the score that 95% of the same-state pairs in the fit stay within, with every
protein given equal weight. A pair is flagged when its score is above the band.

| Contact rule | b0 | b1 | b2 | Band |
|---|--:|--:|--:|--:|
| C-alpha atoms within 8 Å | -5.026 | 0.725 | 0.452 | 1.6959 |
| Closest heavy atoms within 4.5 Å | -4.648 | 0.713 | 0.297 | 1.7051 |

Take the proteinase K entries 5RPQ and 5RPZ in file 1. They come from one study, the worse resolution is 1.22 Å, and
1,062 residue pairs are near the C-alpha cutoff, so about 16.9 contacts should differ. We see 15. The score is 0.89,
inside the band.

The coefficients above are rounded, so recomputed values can be off by about 0.1%. They will not reproduce file 4 or
three of the pairs in file 3. Those pairs belong to the 34 proteins used in the fit, so we scored each one with a fit
that left its protein out. The expected count and the band of that fit are in the files.

## Use

The data are free to use under CC BY 4.0 (see [LICENSE.md](LICENSE.md)). Please cite the article. We will add the
reference here when it is published.

If something is unclear or looks wrong, please open an issue or write to Khaled Elokely, kelokely@uwyo.edu.
