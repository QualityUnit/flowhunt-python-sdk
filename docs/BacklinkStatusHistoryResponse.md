# BacklinkStatusHistoryResponse

Daily backlink counts by status and status-change events.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**days** | [**List[BacklinkStatusHistoryDaySchema]**](BacklinkStatusHistoryDaySchema.md) |  | 

## Example

```python
from flowhunt.models.backlink_status_history_response import BacklinkStatusHistoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkStatusHistoryResponse from a JSON string
backlink_status_history_response_instance = BacklinkStatusHistoryResponse.from_json(json)
# print the JSON string representation of the object
print(BacklinkStatusHistoryResponse.to_json())

# convert the object into a dict
backlink_status_history_response_dict = backlink_status_history_response_instance.to_dict()
# create an instance of BacklinkStatusHistoryResponse from a dict
backlink_status_history_response_from_dict = BacklinkStatusHistoryResponse.from_dict(backlink_status_history_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


