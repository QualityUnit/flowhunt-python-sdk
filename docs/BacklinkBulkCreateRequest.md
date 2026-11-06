# BacklinkBulkCreateRequest

Payload for registering multiple backlinks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[BacklinkCreateRequest]**](BacklinkCreateRequest.md) |  | 

## Example

```python
from flowhunt.models.backlink_bulk_create_request import BacklinkBulkCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkBulkCreateRequest from a JSON string
backlink_bulk_create_request_instance = BacklinkBulkCreateRequest.from_json(json)
# print the JSON string representation of the object
print(BacklinkBulkCreateRequest.to_json())

# convert the object into a dict
backlink_bulk_create_request_dict = backlink_bulk_create_request_instance.to_dict()
# create an instance of BacklinkBulkCreateRequest from a dict
backlink_bulk_create_request_from_dict = BacklinkBulkCreateRequest.from_dict(backlink_bulk_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


