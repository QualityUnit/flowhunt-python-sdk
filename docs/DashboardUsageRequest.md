# DashboardUsageRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**events** | [**List[DashboardUsageRequestEventsInner]**](DashboardUsageRequestEventsInner.md) |  | 

## Example

```python
from flowhunt.models.dashboard_usage_request import DashboardUsageRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DashboardUsageRequest from a JSON string
dashboard_usage_request_instance = DashboardUsageRequest.from_json(json)
# print the JSON string representation of the object
print(DashboardUsageRequest.to_json())

# convert the object into a dict
dashboard_usage_request_dict = dashboard_usage_request_instance.to_dict()
# create an instance of DashboardUsageRequest from a dict
dashboard_usage_request_from_dict = DashboardUsageRequest.from_dict(dashboard_usage_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


