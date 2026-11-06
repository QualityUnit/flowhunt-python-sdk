# AmICitedQuadrantPointResponse

One keyword or page placed on both axes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entity_id** | **str** |  | 
**label** | **str** |  | 
**demand** | **int** |  | 
**visibility** | **float** |  | 
**weighted_position** | **float** |  | [optional] 
**value** | **float** |  | 
**channel** | **str** |  | 
**clicks** | **int** |  | 
**quadrant** | **str** |  | [optional] 
**previous_demand** | **int** |  | [optional] 
**demand_change** | **float** |  | [optional] 
**previous_visibility** | **float** |  | [optional] 
**visibility_change** | **float** |  | [optional] 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_quadrant_point_response import AmICitedQuadrantPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedQuadrantPointResponse from a JSON string
am_i_cited_quadrant_point_response_instance = AmICitedQuadrantPointResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedQuadrantPointResponse.to_json())

# convert the object into a dict
am_i_cited_quadrant_point_response_dict = am_i_cited_quadrant_point_response_instance.to_dict()
# create an instance of AmICitedQuadrantPointResponse from a dict
am_i_cited_quadrant_point_response_from_dict = AmICitedQuadrantPointResponse.from_dict(am_i_cited_quadrant_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


