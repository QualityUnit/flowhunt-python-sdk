# PositionMoverContextEventResponse

One site-wide signal inside the window, shown once above the rows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**MoverContextKind**](MoverContextKind.md) |  | 
**name** | **str** |  | 
**start_date** | **date** |  | 
**end_date** | **date** |  | [optional] 
**url** | **str** |  | [optional] 
**annotation_id** | **str** |  | [optional] 
**category** | **str** |  | [optional] 
**count** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.position_mover_context_event_response import PositionMoverContextEventResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PositionMoverContextEventResponse from a JSON string
position_mover_context_event_response_instance = PositionMoverContextEventResponse.from_json(json)
# print the JSON string representation of the object
print(PositionMoverContextEventResponse.to_json())

# convert the object into a dict
position_mover_context_event_response_dict = position_mover_context_event_response_instance.to_dict()
# create an instance of PositionMoverContextEventResponse from a dict
position_mover_context_event_response_from_dict = PositionMoverContextEventResponse.from_dict(position_mover_context_event_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


