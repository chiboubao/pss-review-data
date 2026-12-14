# Class model of smart product-service systems (RQ1–RQ3)

This folder holds the data of the paper:

> Chiboub, A., Daclin, N., Alix, T., Zacharewicz, G. *A literature-derived class model for smart product-service systems: a systematic review of objects, attributes, and relationships.* Submitted to Advanced Engineering Informatics.

The review follows PRISMA 2020. It includes 142 reports found in Scopus and Web of Science (search of 25 September 2026). From each report, it extracts the objects, attributes and relationships of the model that the report proposes or uses. These are mapped to a common vocabulary, built in eleven iterations of Nickerson's taxonomy development method. The final vocabulary (version 2.9) has 38 classes, 269 attributes, 28 relationship types and 1,080 class-level relationships.

## Contents

| Folder / file | Content |
|---|---|
| `codebook/CODEBOOK_v2_9.md` | Codebook of the class model, version 2.9: classes with definitions, attributes with value types and number of supporting papers, relation types, class-level relations, coding rules and the decisions taken in each round. |
| `codebook/v2_9_recodes.csv` | Rows recoded by the final uniqueness check (version 2.8 to version 2.9). |
| `data/Supplementary_material_S1.xlsx` | The class model (classes with their origin, attributes, class-level relationships) with the number of supporting papers, and the 142 included studies with their representation types and quality appraisal (criteria Q1 to Q7). Same file as Supplementary material S1 of the paper. |
| `data/extraction/Round_1_pilot.xlsx` … `Round_9.xlsx` | Extraction data of the nine extraction rounds (pilot of 10 reports, then 10, 10, 10, 20, 20, 20, 20 and 22 reports). Sheets: Studies, Objects, Attributes, Relations. |
| `prisma/PRISMA_2020_checklist.md` and `.pdf` | Completed PRISMA 2020 checklist with the location of each item in the manuscript. |

## How to read the extraction data

- **One row = one item of one report.** `rec_id` is the identifier of the report (V0001 to V1535, the record ids after de-duplication). `uid` is the row identifier, for example V0749-A41 (report V0749, attribute row 41; O = object, A = attribute, R = relation).
- **Two layers.** Layer 1 keeps the authors' own term, definition and location in the paper. Layer 2 gives the class (K code), the attribute id or the relation type of the vocabulary. Layer 1 is never changed by layer 2.
- **Vocabulary version.** Layer 2 is coded with the vocabulary in force in that round (version given in the column headers, for example `class (v2.3)`). The column `class in v2.x` / `attribute in v2.x` / `relation in v2.x` gives the code after the round's revision. The final codes (version 2.9) are those of the codebook and of Supplementary material S1; `codebook/v2_9_recodes.csv` lists the last recodes.
- **Counted rows.** The column `source` tells whether a row belongs to the report's own model (`own model`, counted) or restates cited work (`adopted from …`), background or requirements (not counted). Rows removed during the reviews are not included. With these rules the nine files hold 2,614 objects, 1,588 attributes and 3,793 relations.
- **Reviewers.** Reviewer 1 extracted and coded every report. Reviewer 2 checked every row of the pilot, then a random 20% of the rows of each report plus every row that proposed a new code, in Rounds 2 to 9 (columns `Reviewer 2 sample`, `check (Reviewer 2)`, `comment (Reviewer 2)`: OK / Change / Delete) and took the decisions recorded in the codebook. The column `change after Reviewer 2` records what was changed after the check. In free-text notes, "R2" also means Reviewer 2.
- **Studies sheet.** One row per report with the modelling approach, the PSS definition used, the number of rows extracted, the quality scores Q1 to Q7 (0 = absent, 1 = partial, 2 = complete; total 0 to 14) and the agreement on the checked rows. The last row gives totals.
- **Not analysed in the paper.** Indicators and parameters were also extracted; they are not part of this repository.

The search strategy and the list of included studies are in the folder [`shared`](../shared).
