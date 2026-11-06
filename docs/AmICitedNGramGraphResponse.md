# AmICitedNGramGraphResponse

The relation between the top words, as nodes and adjacency links.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nodes** | [**List[AmICitedNGramWordNodeResponse]**](AmICitedNGramWordNodeResponse.md) |  | [optional] 
**links** | [**List[AmICitedNGramWordLinkResponse]**](AmICitedNGramWordLinkResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_n_gram_graph_response import AmICitedNGramGraphResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedNGramGraphResponse from a JSON string
am_i_cited_n_gram_graph_response_instance = AmICitedNGramGraphResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedNGramGraphResponse.to_json())

# convert the object into a dict
am_i_cited_n_gram_graph_response_dict = am_i_cited_n_gram_graph_response_instance.to_dict()
# create an instance of AmICitedNGramGraphResponse from a dict
am_i_cited_n_gram_graph_response_from_dict = AmICitedNGramGraphResponse.from_dict(am_i_cited_n_gram_graph_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


