# PositionMoversDateRangeResponse

One inclusive range used by the comparison.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **date** |  | 
**end** | **date** |  | 

## Example

```python
from flowhunt.models.position_movers_date_range_response import PositionMoversDateRangeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PositionMoversDateRangeResponse from a JSON string
position_movers_date_range_response_instance = PositionMoversDateRangeResponse.from_json(json)
# print the JSON string representation of the object
print(PositionMoversDateRangeResponse.to_json())

# convert the object into a dict
position_movers_date_range_response_dict = position_movers_date_range_response_instance.to_dict()
# create an instance of PositionMoversDateRangeResponse from a dict
position_movers_date_range_response_from_dict = PositionMoversDateRangeResponse.from_dict(position_movers_date_range_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


