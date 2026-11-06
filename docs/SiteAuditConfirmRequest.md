# SiteAuditConfirmRequest

Accept a quote and schedule the scan it priced.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** | The quote to confirm. | 

## Example

```python
from flowhunt.models.site_audit_confirm_request import SiteAuditConfirmRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditConfirmRequest from a JSON string
site_audit_confirm_request_instance = SiteAuditConfirmRequest.from_json(json)
# print the JSON string representation of the object
print(SiteAuditConfirmRequest.to_json())

# convert the object into a dict
site_audit_confirm_request_dict = site_audit_confirm_request_instance.to_dict()
# create an instance of SiteAuditConfirmRequest from a dict
site_audit_confirm_request_from_dict = SiteAuditConfirmRequest.from_dict(site_audit_confirm_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


