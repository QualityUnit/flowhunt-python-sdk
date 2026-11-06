# ContentScoreRankingEvidenceSchema

Coverage behind a calibrated range distribution.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requested_depth** | **int** |  | 
**collected_results** | **int** |  | 
**measured_results** | **int** |  | 
**snapshot_source** | **str** |  | 
**complete** | **bool** |  | [optional] 
**snapshot_age_days** | **int** |  | 
**authority_coverage** | **float** |  | 
**measurement_freshness_days** | **int** |  | 

## Example

```python
from flowhunt.models.content_score_ranking_evidence_schema import ContentScoreRankingEvidenceSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoreRankingEvidenceSchema from a JSON string
content_score_ranking_evidence_schema_instance = ContentScoreRankingEvidenceSchema.from_json(json)
# print the JSON string representation of the object
print(ContentScoreRankingEvidenceSchema.to_json())

# convert the object into a dict
content_score_ranking_evidence_schema_dict = content_score_ranking_evidence_schema_instance.to_dict()
# create an instance of ContentScoreRankingEvidenceSchema from a dict
content_score_ranking_evidence_schema_from_dict = ContentScoreRankingEvidenceSchema.from_dict(content_score_ranking_evidence_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


