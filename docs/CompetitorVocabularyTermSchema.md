# CompetitorVocabularyTermSchema

One path term compared against the customer's own host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**term** | **str** |  | 
**words** | **int** |  | 
**own_url_count** | **int** |  | [optional] 
**own_share** | **float** |  | [optional] 
**competitor_hosts** | **int** |  | 
**top_host** | **str** |  | 
**top_url_count** | **int** |  | 
**top_share** | **float** |  | 
**share_delta** | **float** |  | 
**is_gap** | **bool** |  | 
**hosts** | [**List[CompetitorVocabularyTermHostSchema]**](CompetitorVocabularyTermHostSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.competitor_vocabulary_term_schema import CompetitorVocabularyTermSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorVocabularyTermSchema from a JSON string
competitor_vocabulary_term_schema_instance = CompetitorVocabularyTermSchema.from_json(json)
# print the JSON string representation of the object
print(CompetitorVocabularyTermSchema.to_json())

# convert the object into a dict
competitor_vocabulary_term_schema_dict = competitor_vocabulary_term_schema_instance.to_dict()
# create an instance of CompetitorVocabularyTermSchema from a dict
competitor_vocabulary_term_schema_from_dict = CompetitorVocabularyTermSchema.from_dict(competitor_vocabulary_term_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


