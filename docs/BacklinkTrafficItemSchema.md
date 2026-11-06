# BacklinkTrafficItemSchema

One backlink's organic series and the day its link went live.  ``points`` is empty when the domain has no organic source connected, which a reader must not confuse with a page that earned nothing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backlink_id** | **str** |  | 
**destination_url** | **str** |  | 
**created_on** | **date** |  | 
**start_day** | **date** |  | 
**end_day** | **date** |  | 
**points** | [**List[BacklinkTrafficPointSchema]**](BacklinkTrafficPointSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.backlink_traffic_item_schema import BacklinkTrafficItemSchema

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkTrafficItemSchema from a JSON string
backlink_traffic_item_schema_instance = BacklinkTrafficItemSchema.from_json(json)
# print the JSON string representation of the object
print(BacklinkTrafficItemSchema.to_json())

# convert the object into a dict
backlink_traffic_item_schema_dict = backlink_traffic_item_schema_instance.to_dict()
# create an instance of BacklinkTrafficItemSchema from a dict
backlink_traffic_item_schema_from_dict = BacklinkTrafficItemSchema.from_dict(backlink_traffic_item_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


