# IndexNowStatusResponse

Stored-key state and exact self-hosting instructions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**has_key** | **bool** |  | 
**key_source** | **str** |  | [optional] 
**key** | **str** |  | [optional] 
**verification_file_name** | **str** |  | [optional] 
**verification_file_url** | **str** |  | [optional] 
**auto_submit_enabled** | **bool** |  | 

## Example

```python
from flowhunt.models.index_now_status_response import IndexNowStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of IndexNowStatusResponse from a JSON string
index_now_status_response_instance = IndexNowStatusResponse.from_json(json)
# print the JSON string representation of the object
print(IndexNowStatusResponse.to_json())

# convert the object into a dict
index_now_status_response_dict = index_now_status_response_instance.to_dict()
# create an instance of IndexNowStatusResponse from a dict
index_now_status_response_from_dict = IndexNowStatusResponse.from_dict(index_now_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


