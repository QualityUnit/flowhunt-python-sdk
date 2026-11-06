# SiteAuditRuleLinkTrafficCellSchema

One cell of the drift-by-organic-clicks heat map.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**band_index** | **int** |  | 
**traffic_bucket** | **str** |  | 
**links** | **int** |  | 

## Example

```python
from flowhunt.models.site_audit_rule_link_traffic_cell_schema import SiteAuditRuleLinkTrafficCellSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditRuleLinkTrafficCellSchema from a JSON string
site_audit_rule_link_traffic_cell_schema_instance = SiteAuditRuleLinkTrafficCellSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditRuleLinkTrafficCellSchema.to_json())

# convert the object into a dict
site_audit_rule_link_traffic_cell_schema_dict = site_audit_rule_link_traffic_cell_schema_instance.to_dict()
# create an instance of SiteAuditRuleLinkTrafficCellSchema from a dict
site_audit_rule_link_traffic_cell_schema_from_dict = SiteAuditRuleLinkTrafficCellSchema.from_dict(site_audit_rule_link_traffic_cell_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


