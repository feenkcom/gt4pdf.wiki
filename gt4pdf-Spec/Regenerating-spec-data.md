Commands that regenerate or check the data files of `spec/` and `showcases/`, run from the folder named. They use `python` (Python 3) and need no Python packages. Scripts that run mutool take its path with `--mutool <mutool>`, or from the environment variable `GTPDFI_MUTOOL`.

## Fixtures (`spec/`)
- `python make_fixtures.py [name ...]` writes the fixture PDFs, `fixtures/<name>/source.pdf` (no names: every fixture).
- `python reference/run_extractor.py --mutool <mutool> --fixtures fixtures/<name> ...` extracts their dumps with the reference extractor `reference/dump-poc.js`.
- `python validate_dump.py fixtures/<name>/dump` checks a dump against `gtpdfi-dump.schema.json`.
- `python check_validator_rejects.py fixtures/f2-shapes-and-text/dump` runs the rejection cases that the dump reader must reject.

## Corpus (`spec/corpus/`)
- `python make_corpus.py --check` regenerates every corpus PDF in memory and compares it with the file on disk.
- `python make_corpus.py [name ...]` writes them (no names: every document).

## Showcases (`showcases/`)
- `python make_showcases.py --mutool <mutool> --check` regenerates the pairs in memory and compares them with the files on disk.
- `python make_showcases.py --mutool <mutool> [name ...]` writes them (no names: every pair).
- `python analyse_showcases.py <mutool> <dumps directory> [pair ...]` extracts the dumps and writes `analysis.json`, the numbers of `showcases/README.md`.

## Reference scripts (`spec/reference/`)
The scripts that produced the facts, one per rule set (§0.4): `anatomy.py` (byte scan), `attribute.py` (attribution), `crosscheck.py` (operator cross-check), `diffcheck.py` (content diff), `objectdiff.py` (object diff), `pixeldiff.py` (pixel diff) and `optypes.py` (operation types and categories). Read them when a rule is unclear; the instructions win where they differ.

