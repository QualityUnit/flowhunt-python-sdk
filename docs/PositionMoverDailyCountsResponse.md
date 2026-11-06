# PositionMoverDailyCountsResponse

Day-over-day movement series for one entity grain and one window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grain** | [**PositionMoverGrain**](PositionMoverGrain.md) |  | 
**days** | [**List[PositionMoverDailyMovementResponse]**](PositionMoverDailyMovementResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.position_mover_daily_counts_response import PositionMoverDailyCountsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PositionMoverDailyCountsResponse from a JSON string
position_mover_daily_counts_response_instance = PositionMoverDailyCountsResponse.from_json(json)
# print the JSON string representation of the object
print(PositionMoverDailyCountsResponse.to_json())

# convert the object into a dict
position_mover_daily_counts_response_dict = position_mover_daily_counts_response_instance.to_dict()
# create an instance of PositionMoverDailyCountsResponse from a dict
position_mover_daily_counts_response_from_dict = PositionMoverDailyCountsResponse.from_dict(position_mover_daily_counts_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


