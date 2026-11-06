# SiteAuditLinksResponse

Edges into or out of one page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**direction** | **str** |  | 
**include_removed** | **bool** |  | 
**total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 
**links** | [**List[SiteAuditLinkSchema]**](SiteAuditLinkSchema.md) |  | 

## Example

```python
from flowhunt.models.site_audit_links_response import SiteAuditLinksResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditLinksResponse from a JSON string
site_audit_links_response_instance = SiteAuditLinksResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditLinksResponse.to_json())

# convert the object into a dict
site_audit_links_response_dict = site_audit_links_response_instance.to_dict()
# create an instance of SiteAuditLinksResponse from a dict
site_audit_links_response_from_dict = SiteAuditLinksResponse.from_dict(site_audit_links_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


