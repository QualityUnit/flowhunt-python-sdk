# SiteAuditPagesResponse

The run's pages, sorted and paginated, with traffic over the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**sort** | **str** |  | 
**descending** | **bool** |  | 
**page_type** | **str** |  | [optional] 
**content_format** | **str** |  | [optional] 
**content_angle** | **str** |  | [optional] 
**traffic_since** | **date** |  | 
**traffic_until** | **date** |  | 
**total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 
**pages** | [**List[SiteAuditPageSchema]**](SiteAuditPageSchema.md) |  | 

## Example

```python
from flowhunt.models.site_audit_pages_response import SiteAuditPagesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditPagesResponse from a JSON string
site_audit_pages_response_instance = SiteAuditPagesResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditPagesResponse.to_json())

# convert the object into a dict
site_audit_pages_response_dict = site_audit_pages_response_instance.to_dict()
# create an instance of SiteAuditPagesResponse from a dict
site_audit_pages_response_from_dict = SiteAuditPagesResponse.from_dict(site_audit_pages_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


