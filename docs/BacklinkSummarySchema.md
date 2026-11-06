# BacklinkSummarySchema

Domain-wide backlink counts and issue breakdown.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** |  | 
**pending** | **int** |  | 
**active** | **int** |  | 
**lost** | **int** |  | 
**not_found** | **int** |  | 
**unreachable** | **int** |  | 
**dofollow** | **int** |  | 
**with_issues** | **int** |  | 
**issue_counts** | **Dict[str, int]** |  | 

## Example

```python
from flowhunt.models.backlink_summary_schema import BacklinkSummarySchema

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkSummarySchema from a JSON string
backlink_summary_schema_instance = BacklinkSummarySchema.from_json(json)
# print the JSON string representation of the object
print(BacklinkSummarySchema.to_json())

# convert the object into a dict
backlink_summary_schema_dict = backlink_summary_schema_instance.to_dict()
# create an instance of BacklinkSummarySchema from a dict
backlink_summary_schema_from_dict = BacklinkSummarySchema.from_dict(backlink_summary_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


