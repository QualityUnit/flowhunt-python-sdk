# DriftyHeaderSchema

A heading that drifts from its page's body copy.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **str** |  | 
**element_type** | **str** |  | 
**similarity** | **float** |  | 

## Example

```python
from flowhunt.models.drifty_header_schema import DriftyHeaderSchema

# TODO update the JSON string below
json = "{}"
# create an instance of DriftyHeaderSchema from a JSON string
drifty_header_schema_instance = DriftyHeaderSchema.from_json(json)
# print the JSON string representation of the object
print(DriftyHeaderSchema.to_json())

# convert the object into a dict
drifty_header_schema_dict = drifty_header_schema_instance.to_dict()
# create an instance of DriftyHeaderSchema from a dict
drifty_header_schema_from_dict = DriftyHeaderSchema.from_dict(drifty_header_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


