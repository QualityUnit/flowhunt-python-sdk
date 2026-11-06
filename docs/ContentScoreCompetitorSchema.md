# ContentScoreCompetitorSchema

One page that ranks for the keyword.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rank** | **int** |  | [optional] 
**url** | **str** |  | 
**title** | **str** |  | [optional] [default to '']

## Example

```python
from flowhunt.models.content_score_competitor_schema import ContentScoreCompetitorSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoreCompetitorSchema from a JSON string
content_score_competitor_schema_instance = ContentScoreCompetitorSchema.from_json(json)
# print the JSON string representation of the object
print(ContentScoreCompetitorSchema.to_json())

# convert the object into a dict
content_score_competitor_schema_dict = content_score_competitor_schema_instance.to_dict()
# create an instance of ContentScoreCompetitorSchema from a dict
content_score_competitor_schema_from_dict = ContentScoreCompetitorSchema.from_dict(content_score_competitor_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


