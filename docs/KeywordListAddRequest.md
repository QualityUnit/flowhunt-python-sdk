# KeywordListAddRequest

Researched keywords to add to a list.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**keywords** | [**List[KeywordResearchRow]**](KeywordResearchRow.md) |  | 

## Example

```python
from flowhunt.models.keyword_list_add_request import KeywordListAddRequest

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordListAddRequest from a JSON string
keyword_list_add_request_instance = KeywordListAddRequest.from_json(json)
# print the JSON string representation of the object
print(KeywordListAddRequest.to_json())

# convert the object into a dict
keyword_list_add_request_dict = keyword_list_add_request_instance.to_dict()
# create an instance of KeywordListAddRequest from a dict
keyword_list_add_request_from_dict = KeywordListAddRequest.from_dict(keyword_list_add_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


