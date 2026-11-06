# PositionMoverCausesResponse

Possible causes for the rows of one movers read (#9030).  ``rows`` holds only rows with at least one cause, keyed by the same ``entity`` the movers read returns. ``window`` spans both periods: every signal inside it is listed, and none outside it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grain** | [**PositionMoverGrain**](PositionMoverGrain.md) |  | 
**window** | [**PositionMoversDateRangeResponse**](PositionMoversDateRangeResponse.md) |  | 
**rows** | [**List[PositionMoverCausesRowResponse]**](PositionMoverCausesRowResponse.md) |  | [optional] 
**context** | [**List[PositionMoverContextEventResponse]**](PositionMoverContextEventResponse.md) |  | [optional] 
**warnings** | [**List[MoverCauseWarning]**](MoverCauseWarning.md) |  | [optional] 
**keyword_pages_included** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.position_mover_causes_response import PositionMoverCausesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PositionMoverCausesResponse from a JSON string
position_mover_causes_response_instance = PositionMoverCausesResponse.from_json(json)
# print the JSON string representation of the object
print(PositionMoverCausesResponse.to_json())

# convert the object into a dict
position_mover_causes_response_dict = position_mover_causes_response_instance.to_dict()
# create an instance of PositionMoverCausesResponse from a dict
position_mover_causes_response_from_dict = PositionMoverCausesResponse.from_dict(position_mover_causes_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


