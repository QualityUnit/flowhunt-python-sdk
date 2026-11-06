# CoverageRowSchema

How well the cited sources answer one fan-out sub-query (panel A3).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query_text** | **str** |  | 
**status** | **str** |  | 
**best_similarity** | **float** |  | 
**best_source_url** | **str** |  | [optional] 
**per_source_similarity** | **List[float]** |  | [optional] [default to []]

## Example

```python
from flowhunt.models.coverage_row_schema import CoverageRowSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CoverageRowSchema from a JSON string
coverage_row_schema_instance = CoverageRowSchema.from_json(json)
# print the JSON string representation of the object
print(CoverageRowSchema.to_json())

# convert the object into a dict
coverage_row_schema_dict = coverage_row_schema_instance.to_dict()
# create an instance of CoverageRowSchema from a dict
coverage_row_schema_from_dict = CoverageRowSchema.from_dict(coverage_row_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


