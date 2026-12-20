# AnchorUseSchema

One live link's anchor and its type.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**anchor** | **str** |  | 
**anchor_type** | [**AnchorType**](AnchorType.md) |  | 

## Example

```python
from flowhunt.models.anchor_use_schema import AnchorUseSchema

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorUseSchema from a JSON string
anchor_use_schema_instance = AnchorUseSchema.from_json(json)
# print the JSON string representation of the object
print(AnchorUseSchema.to_json())

# convert the object into a dict
anchor_use_schema_dict = anchor_use_schema_instance.to_dict()
# create an instance of AnchorUseSchema from a dict
anchor_use_schema_from_dict = AnchorUseSchema.from_dict(anchor_use_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


