# CommerceManifestDetailSchema

One human-readable fact parsed from a commerce manifest.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **str** |  | 
**value** | **str** |  | 

## Example

```python
from flowhunt.models.commerce_manifest_detail_schema import CommerceManifestDetailSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CommerceManifestDetailSchema from a JSON string
commerce_manifest_detail_schema_instance = CommerceManifestDetailSchema.from_json(json)
# print the JSON string representation of the object
print(CommerceManifestDetailSchema.to_json())

# convert the object into a dict
commerce_manifest_detail_schema_dict = commerce_manifest_detail_schema_instance.to_dict()
# create an instance of CommerceManifestDetailSchema from a dict
commerce_manifest_detail_schema_from_dict = CommerceManifestDetailSchema.from_dict(commerce_manifest_detail_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


