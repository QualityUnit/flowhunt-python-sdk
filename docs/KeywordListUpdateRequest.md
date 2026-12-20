# KeywordListUpdateRequest

Fields to change on a list; at least one must be set.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**name** | **str** |  | [optional] 
**is_shared** | **bool** |  | [optional] 
**is_starred** | **bool** |  | [optional] 

## Example

```python
from flowhunt.models.keyword_list_update_request import KeywordListUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordListUpdateRequest from a JSON string
keyword_list_update_request_instance = KeywordListUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(KeywordListUpdateRequest.to_json())

# convert the object into a dict
keyword_list_update_request_dict = keyword_list_update_request_instance.to_dict()
# create an instance of KeywordListUpdateRequest from a dict
keyword_list_update_request_from_dict = KeywordListUpdateRequest.from_dict(keyword_list_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


