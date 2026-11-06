# PositionMoversResponse

Paged points plus a total within the bounded candidate set.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grain** | [**PositionMoverGrain**](PositionMoverGrain.md) |  | 
**date_range** | [**PositionMoversDateRangeResponse**](PositionMoversDateRangeResponse.md) |  | 
**comparison_date_range** | [**PositionMoversDateRangeResponse**](PositionMoversDateRangeResponse.md) |  | 
**points** | [**List[PositionMoverPointResponse]**](PositionMoverPointResponse.md) |  | [optional] 
**total** | **int** |  | 
**entered_count** | **int** |  | 
**left_count** | **int** |  | 

## Example

```python
from flowhunt.models.position_movers_response import PositionMoversResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PositionMoversResponse from a JSON string
position_movers_response_instance = PositionMoversResponse.from_json(json)
# print the JSON string representation of the object
print(PositionMoversResponse.to_json())

# convert the object into a dict
position_movers_response_dict = position_movers_response_instance.to_dict()
# create an instance of PositionMoversResponse from a dict
position_movers_response_from_dict = PositionMoversResponse.from_dict(position_movers_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


