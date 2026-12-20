# PartnerRefSchema

The link partner a site already belongs to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**partner_id** | **str** |  | 
**name** | **str** |  | 
**stage** | **str** |  | 

## Example

```python
from flowhunt.models.partner_ref_schema import PartnerRefSchema

# TODO update the JSON string below
json = "{}"
# create an instance of PartnerRefSchema from a JSON string
partner_ref_schema_instance = PartnerRefSchema.from_json(json)
# print the JSON string representation of the object
print(PartnerRefSchema.to_json())

# convert the object into a dict
partner_ref_schema_dict = partner_ref_schema_instance.to_dict()
# create an instance of PartnerRefSchema from a dict
partner_ref_schema_from_dict = PartnerRefSchema.from_dict(partner_ref_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


