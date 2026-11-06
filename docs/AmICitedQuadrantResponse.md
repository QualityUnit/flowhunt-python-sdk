# AmICitedQuadrantResponse

The quadrant's points, its split, and what both mean.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedQuadrantDateRangeResponse**](AmICitedQuadrantDateRangeResponse.md) |  | 
**comparison_date_range** | [**AmICitedQuadrantDateRangeResponse**](AmICitedQuadrantDateRangeResponse.md) |  | [optional] 
**scope** | **str** |  | 
**platforms** | **List[str]** |  | [optional] 
**grains** | **Dict[str, str]** |  | [optional] 
**axes** | [**AmICitedQuadrantAxesResponse**](AmICitedQuadrantAxesResponse.md) |  | 
**split** | [**AmICitedQuadrantSplitResponse**](AmICitedQuadrantSplitResponse.md) |  | [optional] 
**min_points_for_split** | **int** |  | 
**points** | [**List[AmICitedQuadrantPointResponse]**](AmICitedQuadrantPointResponse.md) |  | [optional] 
**total** | **int** |  | 
**sampled** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_quadrant_response import AmICitedQuadrantResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedQuadrantResponse from a JSON string
am_i_cited_quadrant_response_instance = AmICitedQuadrantResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedQuadrantResponse.to_json())

# convert the object into a dict
am_i_cited_quadrant_response_dict = am_i_cited_quadrant_response_instance.to_dict()
# create an instance of AmICitedQuadrantResponse from a dict
am_i_cited_quadrant_response_from_dict = AmICitedQuadrantResponse.from_dict(am_i_cited_quadrant_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


