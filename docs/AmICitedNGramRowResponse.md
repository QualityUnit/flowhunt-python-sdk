# AmICitedNGramRowResponse

One phrase, and the traffic of every search term that contains it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ngram** | **str** |  | 
**usage_count** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_n_gram_row_response import AmICitedNGramRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedNGramRowResponse from a JSON string
am_i_cited_n_gram_row_response_instance = AmICitedNGramRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedNGramRowResponse.to_json())

# convert the object into a dict
am_i_cited_n_gram_row_response_dict = am_i_cited_n_gram_row_response_instance.to_dict()
# create an instance of AmICitedNGramRowResponse from a dict
am_i_cited_n_gram_row_response_from_dict = AmICitedNGramRowResponse.from_dict(am_i_cited_n_gram_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


