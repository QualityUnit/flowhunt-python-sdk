# PositionMoverCauseResponse

One possible cause on one row: a correlated signal, not a verdict.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**MoverCauseKind**](MoverCauseKind.md) |  | 
**changed_on** | **date** |  | [optional] 
**page** | **str** |  | [optional] 
**previous_page** | **str** |  | [optional] 
**annotation_id** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**category** | **str** |  | [optional] 
**change** | **float** |  | [optional] 
**count** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.position_mover_cause_response import PositionMoverCauseResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PositionMoverCauseResponse from a JSON string
position_mover_cause_response_instance = PositionMoverCauseResponse.from_json(json)
# print the JSON string representation of the object
print(PositionMoverCauseResponse.to_json())

# convert the object into a dict
position_mover_cause_response_dict = position_mover_cause_response_instance.to_dict()
# create an instance of PositionMoverCauseResponse from a dict
position_mover_cause_response_from_dict = PositionMoverCauseResponse.from_dict(position_mover_cause_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


