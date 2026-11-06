# BacklinkBulkCreateResponse

Created backlinks and per-item bulk failures.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created** | [**List[BacklinkSchema]**](BacklinkSchema.md) |  | [optional] 
**failed** | [**List[BacklinkBulkFailureSchema]**](BacklinkBulkFailureSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.backlink_bulk_create_response import BacklinkBulkCreateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkBulkCreateResponse from a JSON string
backlink_bulk_create_response_instance = BacklinkBulkCreateResponse.from_json(json)
# print the JSON string representation of the object
print(BacklinkBulkCreateResponse.to_json())

# convert the object into a dict
backlink_bulk_create_response_dict = backlink_bulk_create_response_instance.to_dict()
# create an instance of BacklinkBulkCreateResponse from a dict
backlink_bulk_create_response_from_dict = BacklinkBulkCreateResponse.from_dict(backlink_bulk_create_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


