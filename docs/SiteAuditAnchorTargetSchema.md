# SiteAuditAnchorTargetSchema

One destination and how varied the anchors pointing at it are.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**links** | **int** |  | 
**distinct_anchors** | **int** |  | 
**diversity** | **float** |  | [optional] 
**top_anchor** | **str** |  | [optional] 
**top_anchor_share** | **float** |  | [optional] 
**title** | **str** |  | [optional] 
**h1** | **str** |  | [optional] 
**drift** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_anchor_target_schema import SiteAuditAnchorTargetSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditAnchorTargetSchema from a JSON string
site_audit_anchor_target_schema_instance = SiteAuditAnchorTargetSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditAnchorTargetSchema.to_json())

# convert the object into a dict
site_audit_anchor_target_schema_dict = site_audit_anchor_target_schema_instance.to_dict()
# create an instance of SiteAuditAnchorTargetSchema from a dict
site_audit_anchor_target_schema_from_dict = SiteAuditAnchorTargetSchema.from_dict(site_audit_anchor_target_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


