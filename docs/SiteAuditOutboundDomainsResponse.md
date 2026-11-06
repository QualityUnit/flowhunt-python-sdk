# SiteAuditOutboundDomainsResponse

Foreign hosts the domain links to, most linked first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 
**domains** | [**List[SiteAuditOutboundDomainSchema]**](SiteAuditOutboundDomainSchema.md) |  | 

## Example

```python
from flowhunt.models.site_audit_outbound_domains_response import SiteAuditOutboundDomainsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditOutboundDomainsResponse from a JSON string
site_audit_outbound_domains_response_instance = SiteAuditOutboundDomainsResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditOutboundDomainsResponse.to_json())

# convert the object into a dict
site_audit_outbound_domains_response_dict = site_audit_outbound_domains_response_instance.to_dict()
# create an instance of SiteAuditOutboundDomainsResponse from a dict
site_audit_outbound_domains_response_from_dict = SiteAuditOutboundDomainsResponse.from_dict(site_audit_outbound_domains_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


