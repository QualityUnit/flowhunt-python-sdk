# BacklinkSourceMetricsResponse

Full source-page metrics and up to 500 ranked keywords.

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
**keywords** | [**List[BacklinkSourceKeywordSchema]**](BacklinkSourceKeywordSchema.md) |  | [optional] 
**state** | [**SourceMetricsState**](SourceMetricsState.md) |  | 

## Example

```python
from flowhunt.models.backlink_source_metrics_response import BacklinkSourceMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkSourceMetricsResponse from a JSON string
backlink_source_metrics_response_instance = BacklinkSourceMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(BacklinkSourceMetricsResponse.to_json())

# convert the object into a dict
backlink_source_metrics_response_dict = backlink_source_metrics_response_instance.to_dict()
# create an instance of BacklinkSourceMetricsResponse from a dict
backlink_source_metrics_response_from_dict = BacklinkSourceMetricsResponse.from_dict(backlink_source_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


