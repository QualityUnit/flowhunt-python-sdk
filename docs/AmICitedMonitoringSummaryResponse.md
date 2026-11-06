# AmICitedMonitoringSummaryResponse

Prompt counts and forecast AI-response usage for a set of prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**active_prompts** | **int** |  | 
**estimated_monthly_responses** | **float** |  | 
**estimated_monthly_premium_responses** | **float** |  | 
**one_time_responses** | **int** |  | 
**one_time_premium_responses** | **int** |  | 
**estimated_period_remaining_responses** | **int** |  | 
**estimated_period_remaining_premium_responses** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_monitoring_summary_response import AmICitedMonitoringSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMonitoringSummaryResponse from a JSON string
am_i_cited_monitoring_summary_response_instance = AmICitedMonitoringSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMonitoringSummaryResponse.to_json())

# convert the object into a dict
am_i_cited_monitoring_summary_response_dict = am_i_cited_monitoring_summary_response_instance.to_dict()
# create an instance of AmICitedMonitoringSummaryResponse from a dict
am_i_cited_monitoring_summary_response_from_dict = AmICitedMonitoringSummaryResponse.from_dict(am_i_cited_monitoring_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


