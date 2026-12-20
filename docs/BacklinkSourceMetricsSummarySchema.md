# BacklinkSourceMetricsSummarySchema

DataForSEO aggregates and leading keywords for a backlink source page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fetched_at** | **str** |  | [optional] 
**organic_keyword_count** | **int** |  | [optional] 
**organic_etv** | **float** |  | [optional] 
**rank** | **int** |  | [optional] 
**domain_rank** | **int** |  | [optional] 
**spam_score** | **int** |  | [optional] 
**referring_domains** | **int** |  | [optional] 
**backlinks** | **int** |  | [optional] 
**top_keywords** | [**List[BacklinkSourceKeywordSchema]**](BacklinkSourceKeywordSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.backlink_source_metrics_summary_schema import BacklinkSourceMetricsSummarySchema

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkSourceMetricsSummarySchema from a JSON string
backlink_source_metrics_summary_schema_instance = BacklinkSourceMetricsSummarySchema.from_json(json)
# print the JSON string representation of the object
print(BacklinkSourceMetricsSummarySchema.to_json())

# convert the object into a dict
backlink_source_metrics_summary_schema_dict = backlink_source_metrics_summary_schema_instance.to_dict()
# create an instance of BacklinkSourceMetricsSummarySchema from a dict
backlink_source_metrics_summary_schema_from_dict = BacklinkSourceMetricsSummarySchema.from_dict(backlink_source_metrics_summary_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


