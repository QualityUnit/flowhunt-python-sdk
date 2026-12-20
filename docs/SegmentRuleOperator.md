# SegmentRuleOperator

How one predicate compares a mart column to the value beside it.  A closed set, and closed is the point: this enum and the column allowlist are the two things standing between an operator's text box and the SQL the warehouse runs. Anything not named here is rejected rather than passed through, so no operator string can ever reach a statement.  ``contains`` is the only one that is not a bare comparison, and it is here because \"brand contains 'nike'\" is the question a category or brand filter actually asks -- the mart's ``top_brand`` holds whatever the shop's own feed called it, and an exact match on free text finds nothing.

## Enum

* `EQ` (value: `'eq'`)

* `NE` (value: `'ne'`)

* `GT` (value: `'gt'`)

* `GTE` (value: `'gte'`)

* `LT` (value: `'lt'`)

* `LTE` (value: `'lte'`)

* `IN` (value: `'in'`)

* `NOT_IN` (value: `'not_in'`)

* `CONTAINS` (value: `'contains'`)

* `IS_NULL` (value: `'is_null'`)

* `IS_NOT_NULL` (value: `'is_not_null'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


