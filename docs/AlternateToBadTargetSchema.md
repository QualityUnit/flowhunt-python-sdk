# AlternateToBadTargetSchema

An alternate edge whose target redirects, 404s, or is not canonical.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **str** |  | 
**source_url_key** | **str** |  | 
**target_url** | **str** |  | 
**target_url_key** | **str** |  | 
**hreflang** | **str** |  | 
**reason** | **str** |  | 

## Example

```python
from flowhunt.models.alternate_to_bad_target_schema import AlternateToBadTargetSchema

# TODO update the JSON string below
json = "{}"
# create an instance of AlternateToBadTargetSchema from a JSON string
alternate_to_bad_target_schema_instance = AlternateToBadTargetSchema.from_json(json)
# print the JSON string representation of the object
print(AlternateToBadTargetSchema.to_json())

# convert the object into a dict
alternate_to_bad_target_schema_dict = alternate_to_bad_target_schema_instance.to_dict()
# create an instance of AlternateToBadTargetSchema from a dict
alternate_to_bad_target_schema_from_dict = AlternateToBadTargetSchema.from_dict(alternate_to_bad_target_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


