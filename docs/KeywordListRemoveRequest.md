# KeywordListRemoveRequest

Keywords to remove from a list.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**keywords** | **List[str]** |  | 

## Example

```python
from flowhunt.models.keyword_list_remove_request import KeywordListRemoveRequest

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordListRemoveRequest from a JSON string
keyword_list_remove_request_instance = KeywordListRemoveRequest.from_json(json)
# print the JSON string representation of the object
print(KeywordListRemoveRequest.to_json())

# convert the object into a dict
keyword_list_remove_request_dict = keyword_list_remove_request_instance.to_dict()
# create an instance of KeywordListRemoveRequest from a dict
keyword_list_remove_request_from_dict = KeywordListRemoveRequest.from_dict(keyword_list_remove_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


