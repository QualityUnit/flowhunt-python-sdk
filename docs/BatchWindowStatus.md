# BatchWindowStatus

One window's status in the compact batch response.  Adds ``NOT_APPLICABLE`` to the single endpoint's ``WindowStatus`` (a lead-up window that does not exist because the event's kind default -- or an explicit request -- is zero lead days) and folds the request-wide ``GEOGRAPHY_UNAVAILABLE`` in alongside it, since a batch item has no separate top-level status to carry it.

## Enum

* `OK` (value: `'ok'`)

* `PENDING_DATA` (value: `'pending_data'`)

* `INSUFFICIENT_COVERAGE` (value: `'insufficient_coverage'`)

* `GEOGRAPHY_UNAVAILABLE` (value: `'geography_unavailable'`)

* `NOT_APPLICABLE` (value: `'not_applicable'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


