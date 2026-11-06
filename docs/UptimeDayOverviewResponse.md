# UptimeDayOverviewResponse

Serialize one day of maintenance-aware uptime checks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**status** | **str** |  | 
**eligible_checks** | **int** |  | 
**reachable_checks** | **int** |  | 
**degraded_checks** | **int** |  | 

## Example

```python
from flowhunt.models.uptime_day_overview_response import UptimeDayOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeDayOverviewResponse from a JSON string
uptime_day_overview_response_instance = UptimeDayOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(UptimeDayOverviewResponse.to_json())

# convert the object into a dict
uptime_day_overview_response_dict = uptime_day_overview_response_instance.to_dict()
# create an instance of UptimeDayOverviewResponse from a dict
uptime_day_overview_response_from_dict = UptimeDayOverviewResponse.from_dict(uptime_day_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


