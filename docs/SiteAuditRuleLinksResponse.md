# SiteAuditRuleLinksResponse

One page of internal edges, rule-authored or not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**rule_id** | **str** |  | [optional] 
**authored_only** | **bool** |  | 
**total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 
**sampled** | **bool** |  | [optional] [default to False]
**links** | [**List[SiteAuditRuleLinkSchema]**](SiteAuditRuleLinkSchema.md) |  | 

## Example

```python
from flowhunt.models.site_audit_rule_links_response import SiteAuditRuleLinksResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditRuleLinksResponse from a JSON string
site_audit_rule_links_response_instance = SiteAuditRuleLinksResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditRuleLinksResponse.to_json())

# convert the object into a dict
site_audit_rule_links_response_dict = site_audit_rule_links_response_instance.to_dict()
# create an instance of SiteAuditRuleLinksResponse from a dict
site_audit_rule_links_response_from_dict = SiteAuditRuleLinksResponse.from_dict(site_audit_rule_links_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


