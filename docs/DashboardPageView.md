# DashboardPageView


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_id** | **str** |  | 
**occurred_at** | **datetime** |  | 
**kind** | **str** |  | 
**feature** | [**AmICitedDashboardArea**](AmICitedDashboardArea.md) |  | 
**channel** | **str** |  | 

## Example

```python
from flowhunt.models.dashboard_page_view import DashboardPageView

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardPageView from a JSON string
dashboard_page_view_instance = DashboardPageView.from_json(json)
# print the JSON string representation of the object
print(DashboardPageView.to_json())

# convert the object into a dict
dashboard_page_view_dict = dashboard_page_view_instance.to_dict()
# create an instance of DashboardPageView from a dict
dashboard_page_view_from_dict = DashboardPageView.from_dict(dashboard_page_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


