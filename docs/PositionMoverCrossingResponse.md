# PositionMoverCrossingResponse

Cross-tab movement aggregate keyed by explicit row and column axes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grain** | [**PositionMoverGrain**](PositionMoverGrain.md) |  | 
**row_axis** | [**PositionMoverSegmentAxis**](PositionMoverSegmentAxis.md) |  | 
**column_axis** | [**PositionMoverSegmentAxis**](PositionMoverSegmentAxis.md) |  | 
**country_limit** | **int** |  | 
**filter_axis** | [**PositionMoverSegmentAxis**](PositionMoverSegmentAxis.md) |  | 
**filter_value** | **str** |  | 
**cells** | [**List[PositionMoverCrossingCellResponse]**](PositionMoverCrossingCellResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.position_mover_crossing_response import PositionMoverCrossingResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PositionMoverCrossingResponse from a JSON string
position_mover_crossing_response_instance = PositionMoverCrossingResponse.from_json(json)
# print the JSON string representation of the object
print(PositionMoverCrossingResponse.to_json())

# convert the object into a dict
position_mover_crossing_response_dict = position_mover_crossing_response_instance.to_dict()
# create an instance of PositionMoverCrossingResponse from a dict
position_mover_crossing_response_from_dict = PositionMoverCrossingResponse.from_dict(position_mover_crossing_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


