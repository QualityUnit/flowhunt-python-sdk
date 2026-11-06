# BacklinkTrafficResponse

Organic traffic series for the requested backlinks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[BacklinkTrafficItemSchema]**](BacklinkTrafficItemSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.backlink_traffic_response import BacklinkTrafficResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkTrafficResponse from a JSON string
backlink_traffic_response_instance = BacklinkTrafficResponse.from_json(json)
# print the JSON string representation of the object
print(BacklinkTrafficResponse.to_json())

# convert the object into a dict
backlink_traffic_response_dict = backlink_traffic_response_instance.to_dict()
# create an instance of BacklinkTrafficResponse from a dict
backlink_traffic_response_from_dict = BacklinkTrafficResponse.from_dict(backlink_traffic_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


