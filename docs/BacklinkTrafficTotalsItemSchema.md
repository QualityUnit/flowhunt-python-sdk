# BacklinkTrafficTotalsItemSchema

Recent organic clicks and impressions for one backlink's destination.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backlink_id** | **str** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 

## Example

```python
from flowhunt.models.backlink_traffic_totals_item_schema import BacklinkTrafficTotalsItemSchema

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkTrafficTotalsItemSchema from a JSON string
backlink_traffic_totals_item_schema_instance = BacklinkTrafficTotalsItemSchema.from_json(json)
# print the JSON string representation of the object
print(BacklinkTrafficTotalsItemSchema.to_json())

# convert the object into a dict
backlink_traffic_totals_item_schema_dict = backlink_traffic_totals_item_schema_instance.to_dict()
# create an instance of BacklinkTrafficTotalsItemSchema from a dict
backlink_traffic_totals_item_schema_from_dict = BacklinkTrafficTotalsItemSchema.from_dict(backlink_traffic_totals_item_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


