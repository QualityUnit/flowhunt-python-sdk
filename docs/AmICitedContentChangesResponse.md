# AmICitedContentChangesResponse

The content programme's scorecard, its cohorts, and one page of rows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedContentChangeDateRangeResponse**](AmICitedContentChangeDateRangeResponse.md) |  | 
**directory** | **str** |  | 
**change_types** | **List[str]** |  | [optional] 
**settling_days** | **int** |  | 
**sitemap_observed_since** | **date** |  | [optional] 
**edits_observed_since** | **date** |  | [optional] 
**impressions_observed_since** | **date** |  | [optional] 
**scorecards** | [**Dict[str, AmICitedContentChangeScorecardResponse]**](AmICitedContentChangeScorecardResponse.md) |  | [optional] 
**cohorts** | [**List[AmICitedContentChangeCohortResponse]**](AmICitedContentChangeCohortResponse.md) |  | [optional] 
**age_bands** | [**List[AmICitedContentChangeAgeBandResponse]**](AmICitedContentChangeAgeBandResponse.md) |  | [optional] 
**directories** | [**List[AmICitedContentChangeDirectoryResponse]**](AmICitedContentChangeDirectoryResponse.md) |  | [optional] 
**directories_total** | **int** |  | [optional] [default to 0]
**warnings** | **List[str]** |  | [optional] 
**impact_days** | **int** |  | [optional] [default to 0]
**timeline** | [**List[AmICitedContentChangeTimelineDayResponse]**](AmICitedContentChangeTimelineDayResponse.md) |  | [optional] 
**impact** | [**List[AmICitedContentChangeImpactResponse]**](AmICitedContentChangeImpactResponse.md) |  | [optional] 
**monthly_impact** | [**List[AmICitedContentChangeMonthlyImpactResponse]**](AmICitedContentChangeMonthlyImpactResponse.md) |  | [optional] 
**impact_points** | [**List[AmICitedContentChangeImpactPointResponse]**](AmICitedContentChangeImpactPointResponse.md) |  | [optional] 
**items** | [**List[AmICitedContentChangeRowResponse]**](AmICitedContentChangeRowResponse.md) |  | [optional] 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_content_changes_response import AmICitedContentChangesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentChangesResponse from a JSON string
am_i_cited_content_changes_response_instance = AmICitedContentChangesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentChangesResponse.to_json())

# convert the object into a dict
am_i_cited_content_changes_response_dict = am_i_cited_content_changes_response_instance.to_dict()
# create an instance of AmICitedContentChangesResponse from a dict
am_i_cited_content_changes_response_from_dict = AmICitedContentChangesResponse.from_dict(am_i_cited_content_changes_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


