# PositionMoverCrossingCellResponse

One populated intersection of two distinct segment axes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**row_value** | **str** |  | 
**column_value** | **str** |  | 
**gained_count** | **int** |  | 
**lost_count** | **int** |  | 
**unchanged_count** | **int** |  | 
**entered_count** | **int** |  | 
**left_count** | **int** |  | 
**previous_position** | **float** |  | 
**current_position** | **float** |  | 
**total_impressions** | **int** |  | 

## Example

```python
from flowhunt.models.position_mover_crossing_cell_response import PositionMoverCrossingCellResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PositionMoverCrossingCellResponse from a JSON string
position_mover_crossing_cell_response_instance = PositionMoverCrossingCellResponse.from_json(json)
# print the JSON string representation of the object
print(PositionMoverCrossingCellResponse.to_json())

# convert the object into a dict
position_mover_crossing_cell_response_dict = position_mover_crossing_cell_response_instance.to_dict()
# create an instance of PositionMoverCrossingCellResponse from a dict
position_mover_crossing_cell_response_from_dict = PositionMoverCrossingCellResponse.from_dict(position_mover_crossing_cell_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


