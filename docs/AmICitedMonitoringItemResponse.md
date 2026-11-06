# AmICitedMonitoringItemResponse

Forecast AI-response usage and next run for one monitored prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**domain_id** | **str** |  | 
**content** | **str** |  | 
**country** | **str** |  | 
**schedule** | [**AmICitedPromptSchedule**](AmICitedPromptSchedule.md) |  | 
**providers** | **List[str]** |  | [optional] 
**effective_providers** | **List[str]** |  | 
**premium_providers** | **List[str]** |  | 
**estimated_monthly_responses** | **float** |  | 
**estimated_monthly_premium_responses** | **float** |  | 
**one_time_responses** | **int** |  | 
**one_time_premium_responses** | **int** |  | 
**estimated_period_remaining_responses** | **int** |  | 
**estimated_period_remaining_premium_responses** | **int** |  | 
**next_run_at** | **datetime** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_monitoring_item_response import AmICitedMonitoringItemResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMonitoringItemResponse from a JSON string
am_i_cited_monitoring_item_response_instance = AmICitedMonitoringItemResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMonitoringItemResponse.to_json())

# convert the object into a dict
am_i_cited_monitoring_item_response_dict = am_i_cited_monitoring_item_response_instance.to_dict()
# create an instance of AmICitedMonitoringItemResponse from a dict
am_i_cited_monitoring_item_response_from_dict = AmICitedMonitoringItemResponse.from_dict(am_i_cited_monitoring_item_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


