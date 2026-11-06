# TrailingSlashStyle

Which of ``/path`` and ``/path/`` a domain's pages fold to.  There is no answer that is right for every site. Measured over production (2026-08), each domain is overwhelmingly one style or the other: 38 725 of 38 947 URLs slash-terminated on the largest, and 1 671 of 1 674 bare on another. Folding everyone one way would rewrite tens of thousands of URLs to merge a few dozen genuine pairs, and on a slash-style site it would also empty the directory report -- ``page_dirpath`` is the path minus its last segment, so stripping the slash moves every section landing page out of its own section.

## Enum

* `AUTO` (value: `'auto'`)

* `KEEP` (value: `'keep'`)

* `STRIP` (value: `'strip'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


