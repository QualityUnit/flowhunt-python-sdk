# BacklinkBulkActionRequest

One action applied to many backlinks (#11209).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | [**BacklinkBulkAction**](BacklinkBulkAction.md) |  | 
**backlink_ids** | **List[str]** |  | 
**check_interval_seconds** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.backlink_bulk_action_request import BacklinkBulkActionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkBulkActionRequest from a JSON string
backlink_bulk_action_request_instance = BacklinkBulkActionRequest.from_json(json)
# print the JSON string representation of the object
print(BacklinkBulkActionRequest.to_json())

# convert the object into a dict
backlink_bulk_action_request_dict = backlink_bulk_action_request_instance.to_dict()
# create an instance of BacklinkBulkActionRequest from a dict
backlink_bulk_action_request_from_dict = BacklinkBulkActionRequest.from_dict(backlink_bulk_action_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


