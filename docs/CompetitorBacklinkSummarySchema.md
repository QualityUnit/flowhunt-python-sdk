# CompetitorBacklinkSummarySchema

Backlink totals of the competitor in the index.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backlinks** | **int** |  | [optional] 
**referring_domains** | **int** |  | [optional] 
**rank** | **int** | DataForSEO rank, 0-1000 | [optional] 
**spam_score** | **int** |  | [optional] 
**image_links** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.competitor_backlink_summary_schema import CompetitorBacklinkSummarySchema

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorBacklinkSummarySchema from a JSON string
competitor_backlink_summary_schema_instance = CompetitorBacklinkSummarySchema.from_json(json)
# print the JSON string representation of the object
print(CompetitorBacklinkSummarySchema.to_json())

# convert the object into a dict
competitor_backlink_summary_schema_dict = competitor_backlink_summary_schema_instance.to_dict()
# create an instance of CompetitorBacklinkSummarySchema from a dict
competitor_backlink_summary_schema_from_dict = CompetitorBacklinkSummarySchema.from_dict(competitor_backlink_summary_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


