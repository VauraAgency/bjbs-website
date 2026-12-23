# Change log

## 2026-12-23
- Fixed the "Validate images" check falsely reporting 15 missing article images. The articles feed stores images as full raw GitHub URLs, and the validator was treating those URLs as local file paths. It now maps them back to the file in the repo (all 15 files were present).
- Found two article images that were corrupted when first uploaded on Sep 5 (their bytes were decoded as text) and that no page or feed uses: `home-prices-just-fell-...` and `mortgage-rates-just-hit-a-new-2026-high-...`. They still fail the check until removed. Pending Benji's OK to delete.
