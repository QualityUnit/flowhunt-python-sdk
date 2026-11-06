# AmICitedCompetitorVocabularyResponse

Scoped host states and ranked URL-path vocabulary.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**own_host** | **str** |  | 
**words** | **int** |  | 
**hosts** | [**List[CompetitorVocabularyHostSchema]**](CompetitorVocabularyHostSchema.md) |  | [optional] 
**rows** | [**List[CompetitorVocabularyTermSchema]**](CompetitorVocabularyTermSchema.md) |  | [optional] 
**total** | **int** |  | 
**warnings** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_competitor_vocabulary_response import AmICitedCompetitorVocabularyResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCompetitorVocabularyResponse from a JSON string
am_i_cited_competitor_vocabulary_response_instance = AmICitedCompetitorVocabularyResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCompetitorVocabularyResponse.to_json())

# convert the object into a dict
am_i_cited_competitor_vocabulary_response_dict = am_i_cited_competitor_vocabulary_response_instance.to_dict()
# create an instance of AmICitedCompetitorVocabularyResponse from a dict
am_i_cited_competitor_vocabulary_response_from_dict = AmICitedCompetitorVocabularyResponse.from_dict(am_i_cited_competitor_vocabulary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


