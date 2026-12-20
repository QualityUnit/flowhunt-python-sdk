# BacklinkBulkActionResponse

How many of the named backlinks the action changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | [**BacklinkBulkAction**](BacklinkBulkAction.md) |  | 
**affected** | **int** |  | 

## Example

```python
from flowhunt.models.backlink_bulk_action_response import BacklinkBulkActionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkBulkActionResponse from a JSON string
backlink_bulk_action_response_instance = BacklinkBulkActionResponse.from_json(json)
# print the JSON string representation of the object
print(BacklinkBulkActionResponse.to_json())

# convert the object into a dict
backlink_bulk_action_response_dict = backlink_bulk_action_response_instance.to_dict()
# create an instance of BacklinkBulkActionResponse from a dict
backlink_bulk_action_response_from_dict = BacklinkBulkActionResponse.from_dict(backlink_bulk_action_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


