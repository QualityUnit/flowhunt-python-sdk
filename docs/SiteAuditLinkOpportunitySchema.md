# SiteAuditLinkOpportunitySchema

A page the searchers found and the internal graph under-links.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**inbound_internal** | **int** |  | 
**inbound_unique_sources** | **int** |  | 
**pagerank_rank** | **int** |  | [optional] 
**organic_rank** | **int** |  | [optional] 
**link_equity_gap** | **int** |  | [optional] 
**click_depth** | **int** |  | [optional] 
**organic_clicks** | **int** |  | [optional] 
**organic_impressions** | **int** |  | [optional] 
**queries_per_link** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_link_opportunity_schema import SiteAuditLinkOpportunitySchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditLinkOpportunitySchema from a JSON string
site_audit_link_opportunity_schema_instance = SiteAuditLinkOpportunitySchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditLinkOpportunitySchema.to_json())

# convert the object into a dict
site_audit_link_opportunity_schema_dict = site_audit_link_opportunity_schema_instance.to_dict()
# create an instance of SiteAuditLinkOpportunitySchema from a dict
site_audit_link_opportunity_schema_from_dict = SiteAuditLinkOpportunitySchema.from_dict(site_audit_link_opportunity_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


