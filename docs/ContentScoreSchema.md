# ContentScoreSchema

One requested score and, once finished, its result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**score_id** | **str** |  | 
**domain_id** | **str** |  | 
**keyword** | **str** |  | 
**country** | **str** |  | 
**url** | **str** |  | [optional] 
**is_draft** | **bool** |  | 
**article_id** | **str** |  | [optional] 
**source** | **str** |  | 
**status** | **str** |  | 
**error** | **str** |  | [optional] 
**band** | **str** |  | [optional] 
**expected_rank** | **float** |  | [optional] 
**rank_band_low** | **int** |  | [optional] 
**rank_band_high** | **int** |  | [optional] 
**p_top3** | **float** |  | [optional] 
**p_top10** | **float** |  | [optional] 
**model_version** | **int** |  | [optional] 
**ranking_ranges** | [**ContentScoreRankingRangesSchema**](ContentScoreRankingRangesSchema.md) |  | [optional] 
**created_at** | **datetime** |  | 
**completed_at** | **datetime** |  | [optional] 
**result** | [**ContentScoreResultSchema**](ContentScoreResultSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.content_score_schema import ContentScoreSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoreSchema from a JSON string
content_score_schema_instance = ContentScoreSchema.from_json(json)
# print the JSON string representation of the object
print(ContentScoreSchema.to_json())

# convert the object into a dict
content_score_schema_dict = content_score_schema_instance.to_dict()
# create an instance of ContentScoreSchema from a dict
content_score_schema_from_dict = ContentScoreSchema.from_dict(content_score_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


