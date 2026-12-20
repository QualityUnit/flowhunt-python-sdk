# KeywordListCreateRequest

A new saved list, optionally filled with researched keywords.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**country** | **str** | ISO 3166-1 alpha-2 country code. | 
**language** | **str** | ISO 639-1 language code. | 
**name** | **str** |  | 
**is_shared** | **bool** |  | [optional] [default to False]
**keywords** | [**List[KeywordResearchRow]**](KeywordResearchRow.md) |  | [optional] 

## Example

```python
from flowhunt.models.keyword_list_create_request import KeywordListCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordListCreateRequest from a JSON string
keyword_list_create_request_instance = KeywordListCreateRequest.from_json(json)
# print the JSON string representation of the object
print(KeywordListCreateRequest.to_json())

# convert the object into a dict
keyword_list_create_request_dict = keyword_list_create_request_instance.to_dict()
# create an instance of KeywordListCreateRequest from a dict
keyword_list_create_request_from_dict = KeywordListCreateRequest.from_dict(keyword_list_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


