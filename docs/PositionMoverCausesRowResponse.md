# PositionMoverCausesRowResponse

Every possible cause found for one row of the movers read.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entity** | **str** |  | 
**causes** | [**List[PositionMoverCauseResponse]**](PositionMoverCauseResponse.md) |  | 

## Example

```python
from flowhunt.models.position_mover_causes_row_response import PositionMoverCausesRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PositionMoverCausesRowResponse from a JSON string
position_mover_causes_row_response_instance = PositionMoverCausesRowResponse.from_json(json)
# print the JSON string representation of the object
print(PositionMoverCausesRowResponse.to_json())

# convert the object into a dict
position_mover_causes_row_response_dict = position_mover_causes_row_response_instance.to_dict()
# create an instance of PositionMoverCausesRowResponse from a dict
position_mover_causes_row_response_from_dict = PositionMoverCausesRowResponse.from_dict(position_mover_causes_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


