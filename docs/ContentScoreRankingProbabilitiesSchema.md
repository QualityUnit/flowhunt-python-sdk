# ContentScoreRankingProbabilitiesSchema

Four exclusive Google rank-range probabilities.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rank_1_3** | **float** |  | 
**rank_4_10** | **float** |  | 
**rank_11_20** | **float** |  | 
**rank_21_plus** | **float** |  | 

## Example

```python
from flowhunt.models.content_score_ranking_probabilities_schema import ContentScoreRankingProbabilitiesSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoreRankingProbabilitiesSchema from a JSON string
content_score_ranking_probabilities_schema_instance = ContentScoreRankingProbabilitiesSchema.from_json(json)
# print the JSON string representation of the object
print(ContentScoreRankingProbabilitiesSchema.to_json())

# convert the object into a dict
content_score_ranking_probabilities_schema_dict = content_score_ranking_probabilities_schema_instance.to_dict()
# create an instance of ContentScoreRankingProbabilitiesSchema from a dict
content_score_ranking_probabilities_schema_from_dict = ContentScoreRankingProbabilitiesSchema.from_dict(content_score_ranking_probabilities_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


