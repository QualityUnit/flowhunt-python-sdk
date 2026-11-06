# PositionMoverSegmentsResponse

Single-axis segment aggregate for one entity grain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grain** | [**PositionMoverGrain**](PositionMoverGrain.md) |  | 
**axis** | [**PositionMoverSegmentAxis**](PositionMoverSegmentAxis.md) |  | 
**country_limit** | **int** |  | 
**filter_axis** | [**PositionMoverSegmentAxis**](PositionMoverSegmentAxis.md) |  | 
**filter_value** | **str** |  | 
**segments** | [**List[PositionMoverSegmentMetricsResponse]**](PositionMoverSegmentMetricsResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.position_mover_segments_response import PositionMoverSegmentsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PositionMoverSegmentsResponse from a JSON string
position_mover_segments_response_instance = PositionMoverSegmentsResponse.from_json(json)
# print the JSON string representation of the object
print(PositionMoverSegmentsResponse.to_json())

# convert the object into a dict
position_mover_segments_response_dict = position_mover_segments_response_instance.to_dict()
# create an instance of PositionMoverSegmentsResponse from a dict
position_mover_segments_response_from_dict = PositionMoverSegmentsResponse.from_dict(position_mover_segments_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


