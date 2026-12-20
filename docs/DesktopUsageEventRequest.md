# DesktopUsageEventRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_id** | **str** |  | 
**workspace_id** | **str** |  | 
**occurred_at** | **datetime** |  | 
**feature_group** | **str** |  | 
**feature** | **str** |  | 
**client** | **str** |  | 
**channel** | **str** |  | 
**active** | **bool** |  | 
**error** | **bool** |  | 

## Example

```python
from flowhunt.models.desktop_usage_event_request import DesktopUsageEventRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DesktopUsageEventRequest from a JSON string
desktop_usage_event_request_instance = DesktopUsageEventRequest.from_json(json)
# print the JSON string representation of the object
print(DesktopUsageEventRequest.to_json())

# convert the object into a dict
desktop_usage_event_request_dict = desktop_usage_event_request_instance.to_dict()
# create an instance of DesktopUsageEventRequest from a dict
desktop_usage_event_request_from_dict = DesktopUsageEventRequest.from_dict(desktop_usage_event_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


