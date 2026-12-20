# KeywordListsResponse

The lists a caller may see on one domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[KeywordListSummaryResponse]**](KeywordListSummaryResponse.md) |  | 

## Example

```python
from flowhunt.models.keyword_lists_response import KeywordListsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordListsResponse from a JSON string
keyword_lists_response_instance = KeywordListsResponse.from_json(json)
# print the JSON string representation of the object
print(KeywordListsResponse.to_json())

# convert the object into a dict
keyword_lists_response_dict = keyword_lists_response_instance.to_dict()
# create an instance of KeywordListsResponse from a dict
keyword_lists_response_from_dict = KeywordListsResponse.from_dict(keyword_lists_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


