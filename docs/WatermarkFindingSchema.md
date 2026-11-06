# WatermarkFindingSchema

A deterministic text finding without source-context disclosure.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**layer_id** | **str** |  | 
**type** | **str** |  | 
**code_point** | **str** |  | 
**unicode_name** | **str** |  | 
**category** | **str** |  | 
**code_point_index** | **int** |  | 
**byte_offset** | **int** |  | 
**risk** | **str** |  | 
**recommended_action** | **str** |  | 

## Example

```python
from flowhunt.models.watermark_finding_schema import WatermarkFindingSchema

# TODO update the JSON string below
json = "{}"
# create an instance of WatermarkFindingSchema from a JSON string
watermark_finding_schema_instance = WatermarkFindingSchema.from_json(json)
# print the JSON string representation of the object
print(WatermarkFindingSchema.to_json())

# convert the object into a dict
watermark_finding_schema_dict = watermark_finding_schema_instance.to_dict()
# create an instance of WatermarkFindingSchema from a dict
watermark_finding_schema_from_dict = WatermarkFindingSchema.from_dict(watermark_finding_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


