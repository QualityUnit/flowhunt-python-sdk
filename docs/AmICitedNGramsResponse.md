# AmICitedNGramsResponse

The window's phrases, the word graph, and what both were computed from.  Deliberately does not echo the channel, width or window back: the request carried all three, and a field nothing renders is a field nothing keeps honest.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**terms_analysed** | **int** |  | 
**truncated** | **bool** |  | 
**min_usage_count** | **int** |  | 
**graph** | [**AmICitedNGramGraphResponse**](AmICitedNGramGraphResponse.md) |  | 
**ngrams** | [**List[AmICitedNGramRowResponse]**](AmICitedNGramRowResponse.md) |  | [optional] 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_n_grams_response import AmICitedNGramsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedNGramsResponse from a JSON string
am_i_cited_n_grams_response_instance = AmICitedNGramsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedNGramsResponse.to_json())

# convert the object into a dict
am_i_cited_n_grams_response_dict = am_i_cited_n_grams_response_instance.to_dict()
# create an instance of AmICitedNGramsResponse from a dict
am_i_cited_n_grams_response_from_dict = AmICitedNGramsResponse.from_dict(am_i_cited_n_grams_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


