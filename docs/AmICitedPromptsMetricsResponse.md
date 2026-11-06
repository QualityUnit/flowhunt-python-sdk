# AmICitedPromptsMetricsResponse

Response payload for the AmICited prompts metrics view.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**domain_name** | **str** |  | 
**brand_name** | **str** |  | [optional] 
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | 
**stats** | [**AmICitedPromptsStats**](AmICitedPromptsStats.md) |  | [optional] 
**prompts** | [**List[AmICitedPromptMetricRow]**](AmICitedPromptMetricRow.md) |  | 
**total** | **int** |  | 
**sov** | [**List[AmICitedCompetitorEntry]**](AmICitedCompetitorEntry.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_prompts_metrics_response import AmICitedPromptsMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptsMetricsResponse from a JSON string
am_i_cited_prompts_metrics_response_instance = AmICitedPromptsMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptsMetricsResponse.to_json())

# convert the object into a dict
am_i_cited_prompts_metrics_response_dict = am_i_cited_prompts_metrics_response_instance.to_dict()
# create an instance of AmICitedPromptsMetricsResponse from a dict
am_i_cited_prompts_metrics_response_from_dict = AmICitedPromptsMetricsResponse.from_dict(am_i_cited_prompts_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


