# PositionMoverPointResponse

One entity with measurements across both selected periods.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entity** | **str** |  | 
**group** | [**PositionMoverGroup**](PositionMoverGroup.md) |  | 
**previous_position** | **float** |  | 
**current_position** | **float** |  | 
**previous_clicks** | **int** |  | 
**current_clicks** | **int** |  | 
**previous_impressions** | **int** |  | 
**current_impressions** | **int** |  | 
**reason** | [**MoveReason**](MoveReason.md) |  | 
**previous_paid_clicks** | **int** |  | [optional] 
**current_paid_clicks** | **int** |  | [optional] 
**current_gsc_reported** | **bool** |  | 
**url_depth** | **int** |  | [optional] 
**page_type** | **str** |  | [optional] 
**content_format** | **str** |  | [optional] 
**content_angle** | **str** |  | [optional] 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.position_mover_point_response import PositionMoverPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PositionMoverPointResponse from a JSON string
position_mover_point_response_instance = PositionMoverPointResponse.from_json(json)
# print the JSON string representation of the object
print(PositionMoverPointResponse.to_json())

# convert the object into a dict
position_mover_point_response_dict = position_mover_point_response_instance.to_dict()
# create an instance of PositionMoverPointResponse from a dict
position_mover_point_response_from_dict = PositionMoverPointResponse.from_dict(position_mover_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


