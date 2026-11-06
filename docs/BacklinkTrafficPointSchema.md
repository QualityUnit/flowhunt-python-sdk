# BacklinkTrafficPointSchema

Organic clicks and impressions the destination URL earned in one day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 

## Example

```python
from flowhunt.models.backlink_traffic_point_schema import BacklinkTrafficPointSchema

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkTrafficPointSchema from a JSON string
backlink_traffic_point_schema_instance = BacklinkTrafficPointSchema.from_json(json)
# print the JSON string representation of the object
print(BacklinkTrafficPointSchema.to_json())

# convert the object into a dict
backlink_traffic_point_schema_dict = backlink_traffic_point_schema_instance.to_dict()
# create an instance of BacklinkTrafficPointSchema from a dict
backlink_traffic_point_schema_from_dict = BacklinkTrafficPointSchema.from_dict(backlink_traffic_point_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


