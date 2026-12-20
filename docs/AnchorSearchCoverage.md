# AnchorSearchCoverage

Selected-scope completeness and exclusion counters.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**observed_days** | **int** |  | [optional] [default to 0]
**expected_days** | **int** |  | [optional] [default to 0]
**queries** | **int** |  | [optional] [default to 0]
**pages** | **int** |  | [optional] [default to 0]
**graph_unknown_rows** | **int** |  | [optional] [default to 0]
**approximate_rows** | **int** |  | [optional] [default to 0]
**excluded_rows** | **int** |  | [optional] [default to 0]
**zero_link_rows** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.anchor_search_coverage import AnchorSearchCoverage

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorSearchCoverage from a JSON string
anchor_search_coverage_instance = AnchorSearchCoverage.from_json(json)
# print the JSON string representation of the object
print(AnchorSearchCoverage.to_json())

# convert the object into a dict
anchor_search_coverage_dict = anchor_search_coverage_instance.to_dict()
# create an instance of AnchorSearchCoverage from a dict
anchor_search_coverage_from_dict = AnchorSearchCoverage.from_dict(anchor_search_coverage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


