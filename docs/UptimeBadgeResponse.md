# UptimeBadgeResponse

Public badge token state for one monitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**monitor_id** | **str** |  | 
**badge_token** | **str** |  | [optional] 
**public_url** | **str** |  | 

## Example

```python
from flowhunt.models.uptime_badge_response import UptimeBadgeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeBadgeResponse from a JSON string
uptime_badge_response_instance = UptimeBadgeResponse.from_json(json)
# print the JSON string representation of the object
print(UptimeBadgeResponse.to_json())

# convert the object into a dict
uptime_badge_response_dict = uptime_badge_response_instance.to_dict()
# create an instance of UptimeBadgeResponse from a dict
uptime_badge_response_from_dict = UptimeBadgeResponse.from_dict(uptime_badge_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


