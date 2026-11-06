# IndexNowSetKeyRequest

A caller-provided IndexNow key.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**key** | **str** |  | 

## Example

```python
from flowhunt.models.index_now_set_key_request import IndexNowSetKeyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of IndexNowSetKeyRequest from a JSON string
index_now_set_key_request_instance = IndexNowSetKeyRequest.from_json(json)
# print the JSON string representation of the object
print(IndexNowSetKeyRequest.to_json())

# convert the object into a dict
index_now_set_key_request_dict = index_now_set_key_request_instance.to_dict()
# create an instance of IndexNowSetKeyRequest from a dict
index_now_set_key_request_from_dict = IndexNowSetKeyRequest.from_dict(index_now_set_key_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


