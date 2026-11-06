# SiteAuditOutboundDomainSchema

One foreign host the domain links out to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**links** | **int** |  | 
**source_pages** | **int** |  | 
**nofollow_links** | **int** |  | 
**sample_target_url** | **str** |  | 
**first_seen** | **date** |  | 
**last_seen** | **date** |  | 

## Example

```python
from flowhunt.models.site_audit_outbound_domain_schema import SiteAuditOutboundDomainSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditOutboundDomainSchema from a JSON string
site_audit_outbound_domain_schema_instance = SiteAuditOutboundDomainSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditOutboundDomainSchema.to_json())

# convert the object into a dict
site_audit_outbound_domain_schema_dict = site_audit_outbound_domain_schema_instance.to_dict()
# create an instance of SiteAuditOutboundDomainSchema from a dict
site_audit_outbound_domain_schema_from_dict = SiteAuditOutboundDomainSchema.from_dict(site_audit_outbound_domain_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


