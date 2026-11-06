# SiteAuditSignalPagesResponse

Audited URLs carrying a numeric value for one signal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**signal** | **str** |  | 
**pages** | [**List[SiteAuditSignalPageSchema]**](SiteAuditSignalPageSchema.md) |  | 
**total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 
**sampled** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.site_audit_signal_pages_response import SiteAuditSignalPagesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditSignalPagesResponse from a JSON string
site_audit_signal_pages_response_instance = SiteAuditSignalPagesResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditSignalPagesResponse.to_json())

# convert the object into a dict
site_audit_signal_pages_response_dict = site_audit_signal_pages_response_instance.to_dict()
# create an instance of SiteAuditSignalPagesResponse from a dict
site_audit_signal_pages_response_from_dict = SiteAuditSignalPagesResponse.from_dict(site_audit_signal_pages_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


