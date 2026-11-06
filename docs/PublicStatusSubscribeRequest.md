# PublicStatusSubscribeRequest

Payload for public status-page subscription.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **str** |  | 

## Example

```python
from flowhunt.models.public_status_subscribe_request import PublicStatusSubscribeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PublicStatusSubscribeRequest from a JSON string
public_status_subscribe_request_instance = PublicStatusSubscribeRequest.from_json(json)
# print the JSON string representation of the object
print(PublicStatusSubscribeRequest.to_json())

# convert the object into a dict
public_status_subscribe_request_dict = public_status_subscribe_request_instance.to_dict()
# create an instance of PublicStatusSubscribeRequest from a dict
public_status_subscribe_request_from_dict = PublicStatusSubscribeRequest.from_dict(public_status_subscribe_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


