# AmICitedNGramWordLinkResponse

Two words that sit next to each other inside at least one N-gram.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **str** |  | 
**target** | **str** |  | 
**usage_count** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_n_gram_word_link_response import AmICitedNGramWordLinkResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedNGramWordLinkResponse from a JSON string
am_i_cited_n_gram_word_link_response_instance = AmICitedNGramWordLinkResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedNGramWordLinkResponse.to_json())

# convert the object into a dict
am_i_cited_n_gram_word_link_response_dict = am_i_cited_n_gram_word_link_response_instance.to_dict()
# create an instance of AmICitedNGramWordLinkResponse from a dict
am_i_cited_n_gram_word_link_response_from_dict = AmICitedNGramWordLinkResponse.from_dict(am_i_cited_n_gram_word_link_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


