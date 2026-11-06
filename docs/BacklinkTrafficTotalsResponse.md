# BacklinkTrafficTotalsResponse

Organic totals for every backlink of a domain over the recent window.  A backlink the warehouse reported nothing for is absent rather than zero, so the table can tell \"no data\" from \"no clicks\".

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**days** | **int** |  | 
**items** | [**List[BacklinkTrafficTotalsItemSchema]**](BacklinkTrafficTotalsItemSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.backlink_traffic_totals_response import BacklinkTrafficTotalsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkTrafficTotalsResponse from a JSON string
backlink_traffic_totals_response_instance = BacklinkTrafficTotalsResponse.from_json(json)
# print the JSON string representation of the object
print(BacklinkTrafficTotalsResponse.to_json())

# convert the object into a dict
backlink_traffic_totals_response_dict = backlink_traffic_totals_response_instance.to_dict()
# create an instance of BacklinkTrafficTotalsResponse from a dict
backlink_traffic_totals_response_from_dict = BacklinkTrafficTotalsResponse.from_dict(backlink_traffic_totals_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


