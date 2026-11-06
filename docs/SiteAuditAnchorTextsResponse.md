# SiteAuditAnchorTextsResponse

What a domain's internal links say, and what they get wrong.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**scan_date** | **date** |  | 
**links** | **int** |  | 
**distinct_anchors** | **int** |  | 
**diversity** | **float** |  | [optional] 
**empty_anchors** | **int** |  | 
**generic_anchors** | **int** |  | 
**naked_url_anchors** | **int** |  | 
**terms** | [**List[SiteAuditAnchorTermSchema]**](SiteAuditAnchorTermSchema.md) |  | 
**themes** | [**List[SiteAuditAnchorThemeSchema]**](SiteAuditAnchorThemeSchema.md) |  | 
**targets** | [**List[SiteAuditAnchorTargetSchema]**](SiteAuditAnchorTargetSchema.md) |  | 
**attributes** | [**List[SiteAuditLinkAttributeSchema]**](SiteAuditLinkAttributeSchema.md) |  | 

## Example

```python
from flowhunt.models.site_audit_anchor_texts_response import SiteAuditAnchorTextsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditAnchorTextsResponse from a JSON string
site_audit_anchor_texts_response_instance = SiteAuditAnchorTextsResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditAnchorTextsResponse.to_json())

# convert the object into a dict
site_audit_anchor_texts_response_dict = site_audit_anchor_texts_response_instance.to_dict()
# create an instance of SiteAuditAnchorTextsResponse from a dict
site_audit_anchor_texts_response_from_dict = SiteAuditAnchorTextsResponse.from_dict(site_audit_anchor_texts_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


