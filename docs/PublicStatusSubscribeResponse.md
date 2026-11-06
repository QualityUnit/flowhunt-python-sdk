# PublicStatusSubscribeResponse

Generic public subscription response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | 

## Example

```python
from flowhunt.models.public_status_subscribe_response import PublicStatusSubscribeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PublicStatusSubscribeResponse from a JSON string
public_status_subscribe_response_instance = PublicStatusSubscribeResponse.from_json(json)
# print the JSON string representation of the object
print(PublicStatusSubscribeResponse.to_json())

# convert the object into a dict
public_status_subscribe_response_dict = public_status_subscribe_response_instance.to_dict()
# create an instance of PublicStatusSubscribeResponse from a dict
public_status_subscribe_response_from_dict = PublicStatusSubscribeResponse.from_dict(public_status_subscribe_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


