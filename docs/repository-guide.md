# Repository guide and archive policy

*Documentation reconciliation · 14 December 2026*

[Home](../README.md) · [Programme Index](../Programme_Index.md) · [Reading guide](entrypoints.md)

## Source of truth

The [Programme Index](../Programme_Index.md) is the canonical public navigation file. The [JSON index](../gqr_programme_index.json) is derived from that file; its rows record the archive and are not a fresh live registry audit. Use exact version DOIs when citing corrections or distinguishing separate works. Programme identifiers, historical filenames and DOI-family identifiers can differ.

## File map

| Path | Role |
|---|---|
| [README.md](../README.md) | Current front page |
| [Programme_Index.md](../Programme_Index.md) | Current programme and recorded version history |
| [audit-progress.md](audit-progress.md) | Scientific correction queue, publication status and November review reconciliation |
| [overhaul-report.md](overhaul-report.md) | Repair summary, proposed editorial continuity scores and authorial self-review procedure |
| [GQR News](../GQR%5ENEWS.md) | Dated announcements and corrections; historical claims may be superseded |
| [CONCEPTS.md](../CONCEPTS.md), [METHODS.md](../METHODS.md) | Orientation and modelling methods, with historical sections identified |
| [Field_Convergence.md](../Field_Convergence.md) | Literature context and author commentary, not a validation ledger |
| [EverythingAboutGQRupto57.md](../EverythingAboutGQRupto57.md) | Historical AI-assisted synthesis; not current scientific conclusions |
| [Notebook pipeline index](../NOTEBOOK_PIPELINE_INDEX%20%281%29.md) | 2 September archived notebook audit |
| [Untitled1.ipynb](../Untitled1.ipynb) | Archived exploratory origin-of-life notebook; not newly tested |
| [Kernel design notes](../kernel/README.md) | Historical GQR, QGE, WaterGate and CopperGate descriptions; no production code in those directories |
| [mcmanus robot wars quantum.md](../mcmanus%20robot%20wars%20quantum.md) | Exploratory historical dialogue |
| [pdfperGQRversion](../pdfperGQRversion) | Historical filename/size inventory; not authoritative current file list |
| [programme_index_metrics.csv](../programme_index_metrics.csv) | Older partial metrics snapshot; not current usage statistics or DOI authority |
| [astro.config.mjs](../astro.config.mjs) | Preserved site configuration; not a tested or complete application |

The public repository does not contain a complete implementation or all source datasets for every publication.

## Maintaining the record

- Keep `Programme_Index.md` at its existing path, because deposited papers link to it.
- Add new publications and corrected versions to that index first, with provenance and exact DOIs. Update the machine-readable index alongside it.
- Update the [audit and upversion register](audit-progress.md) when a corrective manuscript is prepared, checked or deposited. Record the exact DOI and remaining evidence requirements.
- Put new announcements at the top of the news page, and distinguish announced, published, corrected, restricted and unverified statuses.
- Before substantive upversions, use the proposed dual scientific/editorial review in the [overhaul report](overhaul-report.md): compare original and revised manuscripts, record concessions and surviving arguments, justify ECI component scores, and obtain author approval of the editorial disposition.
- Preserve historical manuscript and notebook variants. Do not silently overwrite scientific source material or substitute a renamed reading copy for a byte-identical original.
- Label archival statistics with their scope and date where known. Never infer scientific validity from views, downloads or a DOI.
- Use a normal Git commit or pull request to keep a reviewable history. No secrets, private correspondence, unpublished patent details or restricted data should be added to this public repository without appropriate clearance.

The December cleanup updates documentation and navigation only. It does not certify the historical claims, rerun notebooks, update historical metrics, grant software licences or change any Zenodo deposit.
