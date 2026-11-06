# AmICitedContentChangeScorecardResponse

How one half of the content programme did.  ``hits`` and ``hit_rate`` are taken over *settled* changes only, so a change too young to judge is neither a hit nor a miss and the rate cannot exceed one. ``changes - settled_changes`` is how much of the programme is pending.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**changes** | **int** |  | 
**settled_changes** | **int** |  | 
**hits** | **int** |  | 
**hit_rate** | **float** |  | [optional] 
**pages_with_impressions** | **int** |  | [optional] [default to 0]
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**position** | **float** |  | [optional] 
**site_clicks** | **int** |  | [optional] [default to 0]
**share_of_site_clicks** | **float** |  | [optional] 
**median_days_to_first_click** | **float** |  | [optional] 
**median_days_impression_to_click** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_content_change_scorecard_response import AmICitedContentChangeScorecardResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentChangeScorecardResponse from a JSON string
am_i_cited_content_change_scorecard_response_instance = AmICitedContentChangeScorecardResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentChangeScorecardResponse.to_json())

# convert the object into a dict
am_i_cited_content_change_scorecard_response_dict = am_i_cited_content_change_scorecard_response_instance.to_dict()
# create an instance of AmICitedContentChangeScorecardResponse from a dict
am_i_cited_content_change_scorecard_response_from_dict = AmICitedContentChangeScorecardResponse.from_dict(am_i_cited_content_change_scorecard_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


