# CompetitorVocabularyHostSchema

Latest stored sitemap-vocabulary state for one scoped host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**is_own_domain** | **bool** |  | 
**has_data** | **bool** |  | 
**day** | **date** |  | [optional] 
**url_total** | **int** |  | 
**terms_stored** | **int** |  | 
**terms_truncated** | **bool** |  | 
**observed_since** | **date** |  | [optional] 

## Example

```python
from flowhunt.models.competitor_vocabulary_host_schema import CompetitorVocabularyHostSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorVocabularyHostSchema from a JSON string
competitor_vocabulary_host_schema_instance = CompetitorVocabularyHostSchema.from_json(json)
# print the JSON string representation of the object
print(CompetitorVocabularyHostSchema.to_json())

# convert the object into a dict
competitor_vocabulary_host_schema_dict = competitor_vocabulary_host_schema_instance.to_dict()
# create an instance of CompetitorVocabularyHostSchema from a dict
competitor_vocabulary_host_schema_from_dict = CompetitorVocabularyHostSchema.from_dict(competitor_vocabulary_host_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


