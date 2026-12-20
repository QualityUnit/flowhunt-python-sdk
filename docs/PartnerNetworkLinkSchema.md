# PartnerNetworkLinkSchema

Domain links rolled up to the partners owning both ends.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_partner_id** | **str** | Empty for the AmICited domain itself | [optional] 
**target_partner_id** | **str** | Empty for the AmICited domain itself | [optional] 
**backlinks** | **int** |  | 
**nofollow** | **int** |  | [optional] [default to 0]
**domain_links** | **int** | Domain pairs behind this partner link | 
**reciprocal** | **bool** |  | 

## Example

```python
from flowhunt.models.partner_network_link_schema import PartnerNetworkLinkSchema

# TODO update the JSON string below
json = "{}"
# create an instance of PartnerNetworkLinkSchema from a JSON string
partner_network_link_schema_instance = PartnerNetworkLinkSchema.from_json(json)
# print the JSON string representation of the object
print(PartnerNetworkLinkSchema.to_json())

# convert the object into a dict
partner_network_link_schema_dict = partner_network_link_schema_instance.to_dict()
# create an instance of PartnerNetworkLinkSchema from a dict
partner_network_link_schema_from_dict = PartnerNetworkLinkSchema.from_dict(partner_network_link_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


