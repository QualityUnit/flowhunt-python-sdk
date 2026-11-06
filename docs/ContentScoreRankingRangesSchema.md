# ContentScoreRankingRangesSchema

Calibrated exclusive ranges, or why evidence was insufficient.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**probabilities** | [**ContentScoreRankingProbabilitiesSchema**](ContentScoreRankingProbabilitiesSchema.md) |  | [optional] 
**most_likely_range** | **str** |  | [optional] 
**reason** | **str** |  | [optional] 
**evidence** | [**ContentScoreRankingEvidenceSchema**](ContentScoreRankingEvidenceSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.content_score_ranking_ranges_schema import ContentScoreRankingRangesSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoreRankingRangesSchema from a JSON string
content_score_ranking_ranges_schema_instance = ContentScoreRankingRangesSchema.from_json(json)
# print the JSON string representation of the object
print(ContentScoreRankingRangesSchema.to_json())

# convert the object into a dict
content_score_ranking_ranges_schema_dict = content_score_ranking_ranges_schema_instance.to_dict()
# create an instance of ContentScoreRankingRangesSchema from a dict
content_score_ranking_ranges_schema_from_dict = ContentScoreRankingRangesSchema.from_dict(content_score_ranking_ranges_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


