# AmICitedMonitoringPreviewResponse

Forecast before and after a proposed monitoring change, without applying it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**before** | [**AmICitedMonitoringSummaryResponse**](AmICitedMonitoringSummaryResponse.md) |  | 
**after** | [**AmICitedMonitoringSummaryResponse**](AmICitedMonitoringSummaryResponse.md) |  | 
**owner_before** | [**AmICitedMonitoringSummaryResponse**](AmICitedMonitoringSummaryResponse.md) |  | 
**owner_after** | [**AmICitedMonitoringSummaryResponse**](AmICitedMonitoringSummaryResponse.md) |  | 
**delta** | [**AmICitedMonitoringDeltaResponse**](AmICitedMonitoringDeltaResponse.md) |  | 
**allowance_after** | [**AmICitedMonitoringProjectedAllowanceResponse**](AmICitedMonitoringProjectedAllowanceResponse.md) |  | 
**deduplicated_count** | **int** |  | 
**period_end** | **datetime** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_monitoring_preview_response import AmICitedMonitoringPreviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMonitoringPreviewResponse from a JSON string
am_i_cited_monitoring_preview_response_instance = AmICitedMonitoringPreviewResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMonitoringPreviewResponse.to_json())

# convert the object into a dict
am_i_cited_monitoring_preview_response_dict = am_i_cited_monitoring_preview_response_instance.to_dict()
# create an instance of AmICitedMonitoringPreviewResponse from a dict
am_i_cited_monitoring_preview_response_from_dict = AmICitedMonitoringPreviewResponse.from_dict(am_i_cited_monitoring_preview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


