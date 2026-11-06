# AmICitedSearchLengthResponse

How long the searches were, once their operators came off.  The operators are removed before the words are counted, so a query's blocklist is not mistaken for its prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bands** | [**List[AmICitedSearchLengthRowResponse]**](AmICitedSearchLengthRowResponse.md) |  | [optional] 
**average_words** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_search_length_response import AmICitedSearchLengthResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSearchLengthResponse from a JSON string
am_i_cited_search_length_response_instance = AmICitedSearchLengthResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSearchLengthResponse.to_json())

# convert the object into a dict
am_i_cited_search_length_response_dict = am_i_cited_search_length_response_instance.to_dict()
# create an instance of AmICitedSearchLengthResponse from a dict
am_i_cited_search_length_response_from_dict = AmICitedSearchLengthResponse.from_dict(am_i_cited_search_length_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


