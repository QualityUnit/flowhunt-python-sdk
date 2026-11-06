# AmICitedNGramWordNodeResponse

One word on the graph, summed over the N-grams it appears in.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**word** | **str** |  | 
**usage_count** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_n_gram_word_node_response import AmICitedNGramWordNodeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedNGramWordNodeResponse from a JSON string
am_i_cited_n_gram_word_node_response_instance = AmICitedNGramWordNodeResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedNGramWordNodeResponse.to_json())

# convert the object into a dict
am_i_cited_n_gram_word_node_response_dict = am_i_cited_n_gram_word_node_response_instance.to_dict()
# create an instance of AmICitedNGramWordNodeResponse from a dict
am_i_cited_n_gram_word_node_response_from_dict = AmICitedNGramWordNodeResponse.from_dict(am_i_cited_n_gram_word_node_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


