# ContentScoreAiCitationSchema

Where the page stands among the ranking pages for AI engines to cite.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expected_place** | **float** |  | 
**of_pages** | **int** |  | 
**p_top3** | **float** |  | 

## Example

```python
from flowhunt.models.content_score_ai_citation_schema import ContentScoreAiCitationSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoreAiCitationSchema from a JSON string
content_score_ai_citation_schema_instance = ContentScoreAiCitationSchema.from_json(json)
# print the JSON string representation of the object
print(ContentScoreAiCitationSchema.to_json())

# convert the object into a dict
content_score_ai_citation_schema_dict = content_score_ai_citation_schema_instance.to_dict()
# create an instance of ContentScoreAiCitationSchema from a dict
content_score_ai_citation_schema_from_dict = ContentScoreAiCitationSchema.from_dict(content_score_ai_citation_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


