# SiteAuditIssuesResponse

The pages that tripped one issue, paginated.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**code** | **str** |  | 
**severity** | **str** |  | 
**category** | **str** |  | 
**total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 
**pages** | [**List[SiteAuditIssuePageSchema]**](SiteAuditIssuePageSchema.md) |  | 

## Example

```python
from flowhunt.models.site_audit_issues_response import SiteAuditIssuesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditIssuesResponse from a JSON string
site_audit_issues_response_instance = SiteAuditIssuesResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditIssuesResponse.to_json())

# convert the object into a dict
site_audit_issues_response_dict = site_audit_issues_response_instance.to_dict()
# create an instance of SiteAuditIssuesResponse from a dict
site_audit_issues_response_from_dict = SiteAuditIssuesResponse.from_dict(site_audit_issues_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


