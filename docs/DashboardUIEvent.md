# DashboardUIEvent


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
from flowhunt.models.dashboard_ui_event import DashboardUIEvent

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardUIEvent from a JSON string
dashboard_ui_event_instance = DashboardUIEvent.from_json(json)
# print the JSON string representation of the object
print(DashboardUIEvent.to_json())

# convert the object into a dict
dashboard_ui_event_dict = dashboard_ui_event_instance.to_dict()
# create an instance of DashboardUIEvent from a dict
dashboard_ui_event_from_dict = DashboardUIEvent.from_dict(dashboard_ui_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


