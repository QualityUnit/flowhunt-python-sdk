# SiteAuditLiveResponse

Run metadata plus a bounded page of live extraction facts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run** | [**SiteAuditRunSchema**](SiteAuditRunSchema.md) |  | 
**active** | **bool** |  | 
**pages** | [**List[SiteAuditLivePageSchema]**](SiteAuditLivePageSchema.md) |  | 
**total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 

## Example

```python
from flowhunt.models.site_audit_live_response import SiteAuditLiveResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditLiveResponse from a JSON string
site_audit_live_response_instance = SiteAuditLiveResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditLiveResponse.to_json())

# convert the object into a dict
site_audit_live_response_dict = site_audit_live_response_instance.to_dict()
# create an instance of SiteAuditLiveResponse from a dict
site_audit_live_response_from_dict = SiteAuditLiveResponse.from_dict(site_audit_live_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


