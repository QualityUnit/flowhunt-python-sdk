# AmICitedSearchLengthRowResponse

One length band, and how many of the window's searches fell in it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**band** | [**SearchLengthBand**](SearchLengthBand.md) |  | 
**searches** | **int** |  | 
**impressions** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_search_length_row_response import AmICitedSearchLengthRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSearchLengthRowResponse from a JSON string
am_i_cited_search_length_row_response_instance = AmICitedSearchLengthRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSearchLengthRowResponse.to_json())

# convert the object into a dict
am_i_cited_search_length_row_response_dict = am_i_cited_search_length_row_response_instance.to_dict()
# create an instance of AmICitedSearchLengthRowResponse from a dict
am_i_cited_search_length_row_response_from_dict = AmICitedSearchLengthRowResponse.from_dict(am_i_cited_search_length_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


