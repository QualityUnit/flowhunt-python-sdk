# CompetitorGapPagesResponse

The stored pages of one competitor gap site (#11366).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** |  | 
**site** | **str** |  | 
**fetched_at** | **str** |  | [optional] 
**competitors** | **List[str]** | The competitors the site links to | [optional] 
**totals** | [**List[GapCompetitorSchema]**](GapCompetitorSchema.md) | Links per competitor in the index; pages hold the top 100 each | [optional] 
**pages** | [**List[GapPageSchema]**](GapPageSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.competitor_gap_pages_response import CompetitorGapPagesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorGapPagesResponse from a JSON string
competitor_gap_pages_response_instance = CompetitorGapPagesResponse.from_json(json)
# print the JSON string representation of the object
print(CompetitorGapPagesResponse.to_json())

# convert the object into a dict
competitor_gap_pages_response_dict = competitor_gap_pages_response_instance.to_dict()
# create an instance of CompetitorGapPagesResponse from a dict
competitor_gap_pages_response_from_dict = CompetitorGapPagesResponse.from_dict(competitor_gap_pages_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


