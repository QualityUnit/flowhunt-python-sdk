# AmICitedPromptDetailResponse

Response payload for the AmICited single-prompt detail view.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**domain_name** | **str** |  | 
**brand_name** | **str** |  | [optional] 
**freshness_impact** | [**AmICitedFreshnessImpact**](AmICitedFreshnessImpact.md) |  | [optional] 
**source_signal_comparison** | [**AmICitedPromptSourceSignalComparison**](AmICitedPromptSourceSignalComparison.md) |  | [optional] 
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | 
**prompt** | [**AmICitedPromptDetailInfo**](AmICitedPromptDetailInfo.md) |  | 
**totals** | [**AmICitedPromptDetailTotals**](AmICitedPromptDetailTotals.md) |  | 
**responses** | [**List[AmICitedPromptDetailResponseEntry]**](AmICitedPromptDetailResponseEntry.md) |  | 
**mentions** | [**List[AmICitedPromptDetailMention]**](AmICitedPromptDetailMention.md) |  | 
**trend** | [**AmICitedPromptDetailTrend**](AmICitedPromptDetailTrend.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_detail_response import AmICitedPromptDetailResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptDetailResponse from a JSON string
am_i_cited_prompt_detail_response_instance = AmICitedPromptDetailResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptDetailResponse.to_json())

# convert the object into a dict
am_i_cited_prompt_detail_response_dict = am_i_cited_prompt_detail_response_instance.to_dict()
# create an instance of AmICitedPromptDetailResponse from a dict
am_i_cited_prompt_detail_response_from_dict = AmICitedPromptDetailResponse.from_dict(am_i_cited_prompt_detail_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


