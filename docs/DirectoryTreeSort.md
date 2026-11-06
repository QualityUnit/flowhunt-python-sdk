# DirectoryTreeSort

Sortable columns of a directory row.  Every numeric column the read returns is here, so the tree sorts by any of them at any depth. ``CLICKS_CHANGE`` only orders meaningfully when a comparison window was asked for; without one it is NULL on every row, and the tie-break on ``directory`` is what the level then falls back to.  The two per-URL members are ratios of columns the row already carries rather than columns of their own: they are what tells a thin section apart from a small one, and sorting on them is the whole point of showing them.  The three ``DELTA_*`` members order by the size of the move against the comparison window, either way, so the directories that moved most come first whether they grew or died. Like ``CLICKS_CHANGE`` they need a comparison.

## Enum

* `DIRECTORY` (value: `'directory'`)

* `URL_COUNT` (value: `'url_count'`)

* `IMPRESSIONS` (value: `'impressions'`)

* `CLICKS` (value: `'clicks'`)

* `CTR` (value: `'ctr'`)

* `AVERAGE_POSITION` (value: `'average_position'`)

* `PAID_CLICKS` (value: `'paid_clicks'`)

* `PAID_IMPRESSIONS` (value: `'paid_impressions'`)

* `CLICKS_CHANGE` (value: `'clicks_change'`)

* `CLICKS_PER_URL` (value: `'clicks_per_url'`)

* `IMPRESSIONS_PER_URL` (value: `'impressions_per_url'`)

* `DELTA_CLICKS` (value: `'delta_clicks'`)

* `DELTA_IMPRESSIONS` (value: `'delta_impressions'`)

* `DELTA_CLICKS_PER_URL` (value: `'delta_clicks_per_url'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


