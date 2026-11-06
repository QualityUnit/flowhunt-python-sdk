# BacklinkDailyStatusResponse

Daily backlink status history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**days** | [**List[BacklinkDayStatusSchema]**](BacklinkDayStatusSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.backlink_daily_status_response import BacklinkDailyStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkDailyStatusResponse from a JSON string
backlink_daily_status_response_instance = BacklinkDailyStatusResponse.from_json(json)
# print the JSON string representation of the object
print(BacklinkDailyStatusResponse.to_json())

# convert the object into a dict
backlink_daily_status_response_dict = backlink_daily_status_response_instance.to_dict()
# create an instance of BacklinkDailyStatusResponse from a dict
backlink_daily_status_response_from_dict = BacklinkDailyStatusResponse.from_dict(backlink_daily_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


