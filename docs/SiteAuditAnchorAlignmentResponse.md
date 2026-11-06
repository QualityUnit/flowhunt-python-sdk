# SiteAuditAnchorAlignmentResponse

How a page is described by its links, by searchers and by its ads.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**since** | **date** |  | 
**until** | **date** |  | 
**anchors** | [**List[SiteAuditTermSchema]**](SiteAuditTermSchema.md) |  | 
**organic_queries** | [**List[SiteAuditTermSchema]**](SiteAuditTermSchema.md) |  | 
**paid_search_terms** | [**List[SiteAuditTermSchema]**](SiteAuditTermSchema.md) |  | 
**anchor_query_overlap** | **float** |  | [optional] 
**anchor_paid_overlap** | **float** |  | [optional] 
**missing_from_anchors** | **List[str]** |  | 

## Example

```python
from flowhunt.models.site_audit_anchor_alignment_response import SiteAuditAnchorAlignmentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditAnchorAlignmentResponse from a JSON string
site_audit_anchor_alignment_response_instance = SiteAuditAnchorAlignmentResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditAnchorAlignmentResponse.to_json())

# convert the object into a dict
site_audit_anchor_alignment_response_dict = site_audit_anchor_alignment_response_instance.to_dict()
# create an instance of SiteAuditAnchorAlignmentResponse from a dict
site_audit_anchor_alignment_response_from_dict = SiteAuditAnchorAlignmentResponse.from_dict(site_audit_anchor_alignment_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


