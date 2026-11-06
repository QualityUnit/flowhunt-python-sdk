# FreshnessCoverageReasonsSchema

Why cited pages carry no date.  ``no_date + fetch_failed + not_checked`` is exactly ``total_urls - analyzed_urls``: ``not_checked`` has no observation yet, ``fetch_failed`` errored or answered something other than 200, ``no_date`` was read and stated no date.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**no_date** | **int** |  | [optional] [default to 0]
**fetch_failed** | **int** |  | [optional] [default to 0]
**not_checked** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.freshness_coverage_reasons_schema import FreshnessCoverageReasonsSchema

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessCoverageReasonsSchema from a JSON string
freshness_coverage_reasons_schema_instance = FreshnessCoverageReasonsSchema.from_json(json)
# print the JSON string representation of the object
print(FreshnessCoverageReasonsSchema.to_json())

# convert the object into a dict
freshness_coverage_reasons_schema_dict = freshness_coverage_reasons_schema_instance.to_dict()
# create an instance of FreshnessCoverageReasonsSchema from a dict
freshness_coverage_reasons_schema_from_dict = FreshnessCoverageReasonsSchema.from_dict(freshness_coverage_reasons_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


