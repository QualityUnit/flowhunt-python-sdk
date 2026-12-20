# KeywordSeedSuggestions

Seed keywords an AI model proposed for a topic.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keywords** | **List[str]** |  | 

## Example

```python
from flowhunt.models.keyword_seed_suggestions import KeywordSeedSuggestions

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordSeedSuggestions from a JSON string
keyword_seed_suggestions_instance = KeywordSeedSuggestions.from_json(json)
# print the JSON string representation of the object
print(KeywordSeedSuggestions.to_json())

# convert the object into a dict
keyword_seed_suggestions_dict = keyword_seed_suggestions_instance.to_dict()
# create an instance of KeywordSeedSuggestions from a dict
keyword_seed_suggestions_from_dict = KeywordSeedSuggestions.from_dict(keyword_seed_suggestions_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


