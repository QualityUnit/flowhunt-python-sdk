# CommerceProtocolSchema

Detected support for one agentic-commerce protocol (ACP / UCP).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**detected** | **bool** |  | [optional] [default to False]
**signals** | **List[str]** |  | [optional] [default to []]
**manifest_url** | **str** |  | [optional] 
**details** | [**List[CommerceManifestDetailSchema]**](CommerceManifestDetailSchema.md) |  | [optional] [default to []]
**capabilities** | **List[str]** |  | [optional] [default to []]

## Example

```python
from flowhunt.models.commerce_protocol_schema import CommerceProtocolSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CommerceProtocolSchema from a JSON string
commerce_protocol_schema_instance = CommerceProtocolSchema.from_json(json)
# print the JSON string representation of the object
print(CommerceProtocolSchema.to_json())

# convert the object into a dict
commerce_protocol_schema_dict = commerce_protocol_schema_instance.to_dict()
# create an instance of CommerceProtocolSchema from a dict
commerce_protocol_schema_from_dict = CommerceProtocolSchema.from_dict(commerce_protocol_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


