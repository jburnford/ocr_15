# ocr_15: raw OCR text

Machine-read text (Chandra 2) of ***The Board of Trade Journal*** (London: Board of Trade), read from the Internet
Archive's scans of the microfilm (Serials in Microfilm). The journal printed tariff changes, trade notices, consular
and colonial reports and commercial intelligence; it was monthly from July 1886 and weekly from 1900.
*The Tropical Agriculturist* (Colombo, 1881–1945) cites it, and it was read in the same run as
[ocr_12](https://github.com/jburnford/ocr_12). Release 1.0.0 holds 1,748 issues, 94,402 scan pages, from July 1886 to 25 December 1930.

This is raw OCR, uncorrected, as the model produced it. It is a data repository: research projects cite and display
passages from these files. The landing page for all the OCR repositories is [jimclifford.ca/ocr](https://jimclifford.ca/ocr/).

**The collection grows.** Not yet read: the first issue of most volumes, 1886–1920 (January and July to 1899, the
first issue of each quarter from 1900; 104 issues, whose scans were fetched separately), 47 other issues of 1904–1930,
and 14 bound volumes scanned by the University of Illinois. Issues printed after 1930 are left out for now. Missing issues are added in later releases, and
later years as the US public-domain date moves (see *Licence*); each release's DOI fixes the set it holds (see *Releases*). A release only adds issues:
files already published do not change.

## Layout

| Path | What |
|---|---|
| `manifest/volumes.tsv` | One row per issue: id, archive.org identifier, title, volume as archive.org gives it, date, pages, OCR settings and date, licence, the scan it was read from (`source_url`), and the path of its text |
| `manifest/excluded.tsv` | Issues read but not published here, with the reason (printed after 1930) |
| `manifest/known_faults.tsv` | Pages where the model looped or invented text (see *OCR*) |
| `text/<decade>/<id>/<id>.md.gz` | The whole issue as one gzipped Markdown file. Tables are HTML `<table>` elements |
| `text/<decade>/<id>/<id>_metadata.json` | Chandra's page metadata (page size, token counts), `page_num` = scan page |
| `scripts/build_cited.py` | Builds this tree (and ocr_12, ocr_13 and ocr_14) from the OCR output |
| `scripts/fetch_ia_meta.py` | Fetches the archive.org item metadata for the scans |

`volume_id` is `<year>_<archive.org identifier>`. The decade folder is that of the issue's year. Read a file
with `zcat`, or `gzip.open(path, "rt")` in Python.

**Page markers.** A line of the form `12------…` opens scan page 12 (pages count from 0, in the order of the scan;
page 0 has no marker). Running heads and page numbers are kept, so the printed page can be read from the page's first
line.

**Dates.** `date` is the issue's date as archive.org gives it: the month for the monthly issues (to 1899), the day
for the weekly ones. The first issue covers July to August 1886, one issue covers 6 to 13 May 1926, and one supplement
covers 19 February to 2 March 1923. 29 supplements and 89 indexes are separate items; an index gives
the months it covers where archive.org does, otherwise the year (`date_note`).

## Citing a passage

Cite the printed issue by date and page as usual, and point to the OCR text at a fixed commit, so that line numbers
never move:

    https://github.com/jburnford/ocr_15/blob/<commit>/text/<decade>/<id>/<id>.md.gz

with the scan page (from the page marker) and the line range in the unzipped file.

## OCR

Chandra 2 (`datalab-to/chandra-ocr-2`) served by vLLM, December 2026, on the University of Saskatchewan's Plato
cluster (A100 GPUs): `chandra --include-headers-footers --paginate_output --max-output-tokens 16000 --no-images
--no-html`, vLLM `--max-model-len 40000`. Every issue was checked before release: one page marker per scan page and
no empty output. Every page was also checked for runaway repetition and for text that is not on the page.

Four pages failed and are listed in `manifest/known_faults.tsv`: on three the model repeated a sentence or list
until it ran out of room (May 1895, scan page 21; June 1896, scan page 185; supplement of 13 March 1919, scan page 52),
and on one it wrote a table that is not on the page (index for 1912, scan page 49). The text of these pages is kept as
the model wrote it; do not use it.

Known limits of the model: rows of large tables (tariff schedules, trade returns) can slip by a line, and figures can
be misread; images are not described; on blank or near-blank pages it sometimes writes invented text. Check a passage
against the scan (`source_url`) before you rely on it.

## Licence

All issues here were printed before 1931, and their scans carry no licence. The journal was a UK government
publication; Crown copyright in a published work lasts 50 years, so it has ended for every issue here. The OCR text is dedicated to the public
domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Issues printed after 1930 are not
published here unless their scan carries an open licence; they are listed in `manifest/excluded.tsv` and come in as
they pass into the US public domain. Each issue's licence is in `manifest/volumes.tsv`, column `licence`. If you hold
rights in any work here, open an issue and it will be removed.

## Releases

- **1.0.0** (December 2026): 1,748 issues, 94,402 scan pages.

## Contact

Jim Clifford, HGIS Lab, University of Saskatchewan.
