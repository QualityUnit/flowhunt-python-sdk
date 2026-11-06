# PositionMoversCountsResponse

Count-only summary for one entity grain and explicit comparison.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grain** | [**PositionMoverGrain**](PositionMoverGrain.md) |  | 
**improved_count** | **int** |  | 
**worsened_count** | **int** |  | 
**unchanged_count** | **int** |  | 
**entered_count** | **int** |  | 
**left_count** | **int** |  | 

## Example

```python
from flowhunt.models.position_movers_counts_response import PositionMoversCountsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PositionMoversCountsResponse from a JSON string
position_movers_counts_response_instance = PositionMoversCountsResponse.from_json(json)
# print the JSON string representation of the object
print(PositionMoversCountsResponse.to_json())

# convert the object into a dict
position_movers_counts_response_dict = position_movers_counts_response_instance.to_dict()
# create an instance of PositionMoversCountsResponse from a dict
position_movers_counts_response_from_dict = PositionMoversCountsResponse.from_dict(position_movers_counts_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


