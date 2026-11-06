# AmICitedContentChangeImpactResponse

How one change type's measurable changes moved, before against after.  ``measured`` counts the edits whose two windows were both measured. A published page has no before window, so its half carries only after-side totals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**change_type** | **str** |  | 
**measured** | **int** |  | [optional] [default to 0]
**clicks_gained** | **int** |  | [optional] [default to 0]
**clicks_lost** | **int** |  | [optional] [default to 0]
**impressions_gained** | **int** |  | [optional] [default to 0]
**impressions_lost** | **int** |  | [optional] [default to 0]
**position_improved** | **int** |  | [optional] [default to 0]
**position_worsened** | **int** |  | [optional] [default to 0]
**before_clicks** | **int** |  | [optional] [default to 0]
**after_clicks** | **int** |  | [optional] [default to 0]
**before_impressions** | **int** |  | [optional] [default to 0]
**after_impressions** | **int** |  | [optional] [default to 0]
**before_position** | **float** |  | [optional] 
**after_position** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_content_change_impact_response import AmICitedContentChangeImpactResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentChangeImpactResponse from a JSON string
am_i_cited_content_change_impact_response_instance = AmICitedContentChangeImpactResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentChangeImpactResponse.to_json())

# convert the object into a dict
am_i_cited_content_change_impact_response_dict = am_i_cited_content_change_impact_response_instance.to_dict()
# create an instance of AmICitedContentChangeImpactResponse from a dict
am_i_cited_content_change_impact_response_from_dict = AmICitedContentChangeImpactResponse.from_dict(am_i_cited_content_change_impact_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


