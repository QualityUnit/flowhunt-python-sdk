# DashboardUsageRequestEventsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_id** | **str** |  | 
**occurred_at** | **datetime** |  | 
**kind** | **str** |  | 
**feature** | [**AmICitedDashboardEvent**](AmICitedDashboardEvent.md) |  | 
**channel** | **str** |  | 

## Example

```python
from flowhunt.models.dashboard_usage_request_events_inner import DashboardUsageRequestEventsInner

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardUsageRequestEventsInner from a JSON string
dashboard_usage_request_events_inner_instance = DashboardUsageRequestEventsInner.from_json(json)
# print the JSON string representation of the object
print(DashboardUsageRequestEventsInner.to_json())

# convert the object into a dict
dashboard_usage_request_events_inner_dict = dashboard_usage_request_events_inner_instance.to_dict()
# create an instance of DashboardUsageRequestEventsInner from a dict
dashboard_usage_request_events_inner_from_dict = DashboardUsageRequestEventsInner.from_dict(dashboard_usage_request_events_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


