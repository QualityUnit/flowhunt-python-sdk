# BacklinkSort

Allowlisted orderings for the backlink audit table.  The two organic orderings are answered from the warehouse rather than the backlink row, so they cost a grouped page read the default ordering does not, and the last status change is answered from the check history. See ``AmICitedBacklinkApplicationService.list_for_domain``.

## Enum

* `CREATED` (value: `'created'`)

* `LAST_CHECKED` (value: `'last_checked'`)

* `LAST_CHANGE` (value: `'last_change'`)

* `CLICKS` (value: `'clicks'`)

* `IMPRESSIONS` (value: `'impressions'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


