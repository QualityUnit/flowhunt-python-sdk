# SourceRefSchema

A cited source the coverage rows reference by column position.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**is_yours** | **bool** |  | 

## Example

```python
from flowhunt.models.source_ref_schema import SourceRefSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SourceRefSchema from a JSON string
source_ref_schema_instance = SourceRefSchema.from_json(json)
# print the JSON string representation of the object
print(SourceRefSchema.to_json())

# convert the object into a dict
source_ref_schema_dict = source_ref_schema_instance.to_dict()
# create an instance of SourceRefSchema from a dict
source_ref_schema_from_dict = SourceRefSchema.from_dict(source_ref_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


