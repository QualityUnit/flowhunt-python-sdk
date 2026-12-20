# PartnerNetworkResponse

The stored partner network scan, grouped by today's partners.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** |  | 
**fetched_at** | **str** |  | [optional] 
**domains** | [**List[NetworkDomainSchema]**](NetworkDomainSchema.md) |  | [optional] 
**links** | [**List[NetworkLinkSchema]**](NetworkLinkSchema.md) |  | [optional] 
**partner_links** | [**List[PartnerNetworkLinkSchema]**](PartnerNetworkLinkSchema.md) |  | [optional] 
**clusters** | [**List[LinkClusterSchema]**](LinkClusterSchema.md) |  | [optional] 
**swap_share** | [**SwapShareSchema**](SwapShareSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.partner_network_response import PartnerNetworkResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PartnerNetworkResponse from a JSON string
partner_network_response_instance = PartnerNetworkResponse.from_json(json)
# print the JSON string representation of the object
print(PartnerNetworkResponse.to_json())

# convert the object into a dict
partner_network_response_dict = partner_network_response_instance.to_dict()
# create an instance of PartnerNetworkResponse from a dict
partner_network_response_from_dict = PartnerNetworkResponse.from_dict(partner_network_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


