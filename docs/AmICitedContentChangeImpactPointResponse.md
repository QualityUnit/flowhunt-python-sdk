# AmICitedContentChangeImpactPointResponse

One change drawn on the before/after charts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **str** |  | 
**change_type** | **str** |  | 
**changed_on** | **date** |  | 
**before_clicks** | **int** |  | [optional] 
**after_clicks** | **int** |  | [optional] 
**before_impressions** | **int** |  | [optional] 
**after_impressions** | **int** |  | [optional] 
**before_position** | **float** |  | [optional] 
**after_position** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_content_change_impact_point_response import AmICitedContentChangeImpactPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentChangeImpactPointResponse from a JSON string
am_i_cited_content_change_impact_point_response_instance = AmICitedContentChangeImpactPointResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentChangeImpactPointResponse.to_json())

# convert the object into a dict
am_i_cited_content_change_impact_point_response_dict = am_i_cited_content_change_impact_point_response_instance.to_dict()
# create an instance of AmICitedContentChangeImpactPointResponse from a dict
am_i_cited_content_change_impact_point_response_from_dict = AmICitedContentChangeImpactPointResponse.from_dict(am_i_cited_content_change_impact_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


