# CompetitorGapRowSchema

A site linking to the competitors and not to the domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** |  | 
**rank** | **int** | Rank of its links to the competitors, 0-1000 | [optional] 
**spam_score** | **int** | Spam score of its links to the competitors | [optional] 
**domain_rank** | **int** | The site&#39;s own domain rank, 0-1000 | [optional] 
**domain_spam_score** | **int** |  | [optional] 
**referring_domains** | **int** |  | [optional] 
**backlinks** | **int** |  | [optional] 
**organic_etv** | **float** | Estimated monthly organic traffic | [optional] 
**organic_keywords** | **int** |  | [optional] 
**competitors** | [**List[GapCompetitorSchema]**](GapCompetitorSchema.md) |  | [optional] 
**partner** | [**PartnerRefSchema**](PartnerRefSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.competitor_gap_row_schema import CompetitorGapRowSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorGapRowSchema from a JSON string
competitor_gap_row_schema_instance = CompetitorGapRowSchema.from_json(json)
# print the JSON string representation of the object
print(CompetitorGapRowSchema.to_json())

# convert the object into a dict
competitor_gap_row_schema_dict = competitor_gap_row_schema_instance.to_dict()
# create an instance of CompetitorGapRowSchema from a dict
competitor_gap_row_schema_from_dict = CompetitorGapRowSchema.from_dict(competitor_gap_row_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


