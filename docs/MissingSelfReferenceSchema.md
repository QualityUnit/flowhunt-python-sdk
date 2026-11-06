# MissingSelfReferenceSchema

A page that declares alternates to others but never to itself.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**url_key** | **str** |  | 
**declared_hreflangs** | **List[str]** |  | 

## Example

```python
from flowhunt.models.missing_self_reference_schema import MissingSelfReferenceSchema

# TODO update the JSON string below
json = "{}"
# create an instance of MissingSelfReferenceSchema from a JSON string
missing_self_reference_schema_instance = MissingSelfReferenceSchema.from_json(json)
# print the JSON string representation of the object
print(MissingSelfReferenceSchema.to_json())

# convert the object into a dict
missing_self_reference_schema_dict = missing_self_reference_schema_instance.to_dict()
# create an instance of MissingSelfReferenceSchema from a dict
missing_self_reference_schema_from_dict = MissingSelfReferenceSchema.from_dict(missing_self_reference_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


