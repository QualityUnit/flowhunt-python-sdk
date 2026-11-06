# AmICitedQuadrantAxesResponse

What each encoding actually measures.  Every field here is something the picture cannot say for itself: two charts with different axis definitions look identical.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**demand_metric** | **str** |  | 
**visibility_axis** | **str** |  | 
**value_metric** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_quadrant_axes_response import AmICitedQuadrantAxesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedQuadrantAxesResponse from a JSON string
am_i_cited_quadrant_axes_response_instance = AmICitedQuadrantAxesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedQuadrantAxesResponse.to_json())

# convert the object into a dict
am_i_cited_quadrant_axes_response_dict = am_i_cited_quadrant_axes_response_instance.to_dict()
# create an instance of AmICitedQuadrantAxesResponse from a dict
am_i_cited_quadrant_axes_response_from_dict = AmICitedQuadrantAxesResponse.from_dict(am_i_cited_quadrant_axes_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


