# CagePixel Puzzle Dataset

Daily and practice puzzles for CagePixel (https://cagepixel.com): Killer Sudoku, Nonogram, Jigsaw Sudoku and Shikaku. Every puzzle is engine-generated and independently verified to have a unique solution.

- Version date: 2027-01-01 (Shikaku practice bank added; daily bank as of 2026-12-10) (matches the CagePixel build of the same date; daily puzzles run 2026-12-04 to 2027-03-03).
- License: CC BY 4.0. Credit CagePixel and link https://cagepixel.com.
- Source: https://github.com/wobuliangren/cagepixel-data (live since 2026-12-13; Zenodo DOI 10.5281/zenodo.25143945, Figshare DOI 10.6084/m9.figshare.35307028, Hugging Face mirror petimportguide/cagepixel-data).

## Contents (295 files, ~55 MB, all under `cagepixel-puzzles/`)

- `cagepixel-puzzles/manifest.json` — dataset manifest: games, difficulties, date range, counts (293 puzzle files; 5,320 puzzles).
- `cagepixel-puzzles/shape-registry.jsonl` — Nonogram shape registry.
- `cagepixel-puzzles/killer/` — daily puzzles 2026-12-04 to 2027-03-03 (one JSON per day, 4 difficulties per file: Easy/Medium/Hard/Expert) plus practice banks `practice-Easy.json`, `practice-Medium.json`, `practice-Hard.json`, `practice-Expert.json` (200 puzzles each).
- `cagepixel-puzzles/nonogram/` — daily puzzles (5x5/10x10/15x15 rotating) plus practice banks `practice-Easy.json` (5x5), `practice-Medium.json` (10x10), `practice-Hard.json` (15x15), 200 puzzles each.
- `cagepixel-puzzles/jigsaw/` — daily puzzles (Easy/Medium/Hard) plus practice banks, 200 puzzles each.
- `cagepixel-puzzles/shikaku/` — practice banks only (no daily bank): sizes 5/7/10/15 (Easy/Medium/Hard) and 20 (Expert), 13 files, 200 puzzles each, 2,600 total.

## File format

Each daily JSON is a list of puzzle objects with at least: `id`, `seed`, `game`, `difficulty`, `solution`, `date`. Killer puzzles add `cageIds`, `cages`, `techniques`, `path`, `construction`. Jigsaw puzzles add `givens`, `regions`. Nonogram puzzles add `rows`, `cols`, `size`, `basis`, `source`. Practice banks use the same object shape without `date`.

## Updates

GitHub mirror syncs daily (new or changed files pushed automatically). Zenodo, Figshare and Hugging Face mirrors follow the GitHub dataset.

