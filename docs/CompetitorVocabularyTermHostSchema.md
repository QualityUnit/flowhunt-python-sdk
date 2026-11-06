# CompetitorVocabularyTermHostSchema

One host's prevalence and examples for a path term.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**url_count** | **int** |  | 
**share** | **float** |  | 
**sample_urls** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.competitor_vocabulary_term_host_schema import CompetitorVocabularyTermHostSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorVocabularyTermHostSchema from a JSON string
competitor_vocabulary_term_host_schema_instance = CompetitorVocabularyTermHostSchema.from_json(json)
# print the JSON string representation of the object
print(CompetitorVocabularyTermHostSchema.to_json())

# convert the object into a dict
competitor_vocabulary_term_host_schema_dict = competitor_vocabulary_term_host_schema_instance.to_dict()
# create an instance of CompetitorVocabularyTermHostSchema from a dict
competitor_vocabulary_term_host_schema_from_dict = CompetitorVocabularyTermHostSchema.from_dict(competitor_vocabulary_term_host_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


