# SiteAuditRuleLinkSchema

One anchor and the page it points at, with how often the site links it.  Rolled up from the edges: `links` folds in every anchor with this wording, placement and destination, and `source_pages` is how many pages carry one. The source page is deliberately not here, because the question this row answers is which wording points where, not where each instance sits.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_url** | **str** |  | 
**links** | **int** |  | 
**source_pages** | **int** |  | 
**link_rule_id** | **str** |  | [optional] 
**matched_rule_id** | **str** |  | [optional] 
**rule_match** | **bool** |  | [optional] [default to False]
**anchor_variants_complete** | **bool** |  | [optional] 
**keyword** | **str** |  | [optional] 
**anchor_text** | **str** |  | [optional] 
**link_title** | **str** |  | [optional] 
**placement** | **str** |  | 
**drift_from_keyword** | **float** |  | [optional] 
**drift_from_destination** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_rule_link_schema import SiteAuditRuleLinkSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditRuleLinkSchema from a JSON string
site_audit_rule_link_schema_instance = SiteAuditRuleLinkSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditRuleLinkSchema.to_json())

# convert the object into a dict
site_audit_rule_link_schema_dict = site_audit_rule_link_schema_instance.to_dict()
# create an instance of SiteAuditRuleLinkSchema from a dict
site_audit_rule_link_schema_from_dict = SiteAuditRuleLinkSchema.from_dict(site_audit_rule_link_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


