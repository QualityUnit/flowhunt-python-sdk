# SiteAuditRuleLinkDriftResponse

The aggregates behind the rule-link drift charts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**rule_id** | **str** |  | [optional] 
**authored_only** | **bool** |  | 
**average_drift_from_destination** | **float** |  | [optional] 
**links_with_destination_drift** | **int** |  | 
**average_drift_from_keyword** | **float** |  | [optional] 
**links_with_keyword_drift** | **int** |  | 
**unmeasured_links** | **int** |  | 
**bands** | [**List[SiteAuditRuleLinkDriftBandSchema]**](SiteAuditRuleLinkDriftBandSchema.md) |  | 
**traffic_buckets** | **List[str]** |  | 
**traffic_by_drift** | [**List[SiteAuditRuleLinkTrafficCellSchema]**](SiteAuditRuleLinkTrafficCellSchema.md) |  | 

## Example

```python
from flowhunt.models.site_audit_rule_link_drift_response import SiteAuditRuleLinkDriftResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditRuleLinkDriftResponse from a JSON string
site_audit_rule_link_drift_response_instance = SiteAuditRuleLinkDriftResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditRuleLinkDriftResponse.to_json())

# convert the object into a dict
site_audit_rule_link_drift_response_dict = site_audit_rule_link_drift_response_instance.to_dict()
# create an instance of SiteAuditRuleLinkDriftResponse from a dict
site_audit_rule_link_drift_response_from_dict = SiteAuditRuleLinkDriftResponse.from_dict(site_audit_rule_link_drift_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


