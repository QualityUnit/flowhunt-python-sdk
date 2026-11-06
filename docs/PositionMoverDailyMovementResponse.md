# PositionMoverDailyMovementResponse

One day's gained and lost counts against the day before it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**gained_count** | **int** |  | 
**lost_count** | **int** |  | 

## Example

```python
from flowhunt.models.position_mover_daily_movement_response import PositionMoverDailyMovementResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PositionMoverDailyMovementResponse from a JSON string
position_mover_daily_movement_response_instance = PositionMoverDailyMovementResponse.from_json(json)
# print the JSON string representation of the object
print(PositionMoverDailyMovementResponse.to_json())

# convert the object into a dict
position_mover_daily_movement_response_dict = position_mover_daily_movement_response_instance.to_dict()
# create an instance of PositionMoverDailyMovementResponse from a dict
position_mover_daily_movement_response_from_dict = PositionMoverDailyMovementResponse.from_dict(position_mover_daily_movement_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


