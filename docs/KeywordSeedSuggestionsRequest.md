# KeywordSeedSuggestionsRequest

A topic to propose seed keywords for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**country** | **str** | ISO 3166-1 alpha-2 country code. | 
**language** | **str** | ISO 639-1 language code. | 
**topic** | **str** |  | 

## Example

```python
from flowhunt.models.keyword_seed_suggestions_request import KeywordSeedSuggestionsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordSeedSuggestionsRequest from a JSON string
keyword_seed_suggestions_request_instance = KeywordSeedSuggestionsRequest.from_json(json)
# print the JSON string representation of the object
print(KeywordSeedSuggestionsRequest.to_json())

# convert the object into a dict
keyword_seed_suggestions_request_dict = keyword_seed_suggestions_request_instance.to_dict()
# create an instance of KeywordSeedSuggestionsRequest from a dict
keyword_seed_suggestions_request_from_dict = KeywordSeedSuggestionsRequest.from_dict(keyword_seed_suggestions_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


