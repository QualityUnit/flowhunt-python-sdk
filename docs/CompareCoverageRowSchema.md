# CompareCoverageRowSchema

Per-query coverage of the target vs the cited pages.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query_text** | **str** |  | 
**target_similarity** | **float** |  | 
**best_cited_similarity** | **float** |  | 
**status** | **str** |  | 

## Example

```python
from flowhunt.models.compare_coverage_row_schema import CompareCoverageRowSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CompareCoverageRowSchema from a JSON string
compare_coverage_row_schema_instance = CompareCoverageRowSchema.from_json(json)
# print the JSON string representation of the object
print(CompareCoverageRowSchema.to_json())

# convert the object into a dict
compare_coverage_row_schema_dict = compare_coverage_row_schema_instance.to_dict()
# create an instance of CompareCoverageRowSchema from a dict
compare_coverage_row_schema_from_dict = CompareCoverageRowSchema.from_dict(compare_coverage_row_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


