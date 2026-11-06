# ContentScoreResultSchema

What the model concluded about the page against the keyword's results.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**band** | **str** |  | [optional] 
**expected_rank** | **float** |  | [optional] 
**rank_band_80** | **List[int]** |  | [optional] 
**p_top3** | **float** |  | [optional] 
**p_top10** | **float** |  | [optional] 
**content_rank** | **int** |  | [optional] 
**competitors_scored** | **int** |  | 
**model_version** | **int** |  | 
**snapshot_date** | **str** |  | 
**page** | [**ContentScorePageSchema**](ContentScorePageSchema.md) |  | 
**competitors** | [**List[ContentScoreCompetitorSchema]**](ContentScoreCompetitorSchema.md) |  | 
**questions** | **List[str]** |  | 
**fixes** | [**List[ContentScoreFixSchema]**](ContentScoreFixSchema.md) |  | 
**writing_targets** | [**ContentScoreTargetsSchema**](ContentScoreTargetsSchema.md) |  | 
**brief** | [**ContentBriefSchema**](ContentBriefSchema.md) |  | [optional] 
**ai_citation** | [**ContentScoreAiCitationSchema**](ContentScoreAiCitationSchema.md) |  | [optional] 
**signal_comparison** | [**ContentScoreSignalComparisonSchema**](ContentScoreSignalComparisonSchema.md) |  | [optional] 
**ranking_ranges** | [**ContentScoreRankingRangesSchema**](ContentScoreRankingRangesSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.content_score_result_schema import ContentScoreResultSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoreResultSchema from a JSON string
content_score_result_schema_instance = ContentScoreResultSchema.from_json(json)
# print the JSON string representation of the object
print(ContentScoreResultSchema.to_json())

# convert the object into a dict
content_score_result_schema_dict = content_score_result_schema_instance.to_dict()
# create an instance of ContentScoreResultSchema from a dict
content_score_result_schema_from_dict = ContentScoreResultSchema.from_dict(content_score_result_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


