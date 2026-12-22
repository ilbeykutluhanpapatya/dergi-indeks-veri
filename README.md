# dergi-indeks-veri

Data files for the **Dergi İndeks Rehberi** journal index lookup at
[www.ilbeykutluhanpapatya.com/dergi](https://www.ilbeykutluhanpapatya.com/dergi).

For each journal: indexing status in Scopus, Web of Science Core Collection (SCIE, SSCI, AHCI, ESCI),
SCImago SJR, ABDC, FT50, UTD24, DOAJ, MEDLINE / PubMed, ERIH PLUS, EconLit, Ei Compendex and CCF,
plus OpenAlex publication and citation metrics and Retraction Watch retraction counts.
Records from the lists below were matched on ISSN.

## Files

| Path | Content |
|---|---|
| `data/meta.json` | build date, source versions, coverage counts |
| `data/arama.json.gz` | search index (column arrays, gzip) |
| `data/d/NNN.json.gz` | journal detail records, sharded by FNV-1a(jid) mod 512 (gzip) |

## Sources and licences

| Source | Used for | Terms |
|---|---|---|
| [Elsevier Scopus Source List](https://www.elsevier.com/products/scopus/content/content-policy-and-selection) | Scopus status, coverage, subject areas, discontinuations | Elsevier |
| [SCImago Journal & Country Rank](https://www.scimagojr.com/) | SJR, SJR quartile, H-index, categories | SCImago |
| [Clarivate Master Journal List](https://mjl.clarivate.com/) | Web of Science Core Collection membership and categories | Clarivate |
| [ABDC Journal Quality List](https://abdc.edu.au/abdc-journal-quality-list/) | ABDC ratings 2010–2025 | ABDC |
| [DOAJ](https://doaj.org/) | DOAJ membership, licence, APC, review process | CC BY-SA 4.0 |
| [NLM Catalog](https://www.ncbi.nlm.nih.gov/nlmcatalog) | PubMed records | NLM |
| [ERIH PLUS](https://erihplus.hkdir.no/) | ERIH PLUS membership | CC BY-NC 4.0 |
| [AEA EconLit journal list](https://www.aeaweb.org/econlit/journal_list.php) | EconLit coverage | AEA |
| [Elsevier Compendex Source List](https://www.elsevier.com/products/engineering-village/databases/compendex) | Compendex membership | Elsevier |
| [OpenAlex](https://openalex.org/) | FT50, UTD24, CCF, MEDLINE flags; works, citations, 2-year mean citedness, h-index, APC list price | CC0 |
| [Retraction Watch Database](https://retractionwatch.com/) via Crossref | retraction counts | Crossref / Retraction Watch |

Journal Impact Factor and JCR quartiles are **not** included.

This project is not affiliated with or endorsed by any of the providers above. All marks belong to their owners.
Check a journal's status with the official source before submitting a manuscript.

Because DOAJ data is CC BY-SA 4.0 and ERIH PLUS data is CC BY-NC 4.0, the compiled files are shared
non-commercially under the same terms, with attribution to the sources above.
