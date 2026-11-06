# SiteAuditStopResponse

The run after a stop was requested.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run** | [**SiteAuditRunSchema**](SiteAuditRunSchema.md) |  | 

## Example

```python
from flowhunt.models.site_audit_stop_response import SiteAuditStopResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditStopResponse from a JSON string
site_audit_stop_response_instance = SiteAuditStopResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditStopResponse.to_json())

# convert the object into a dict
site_audit_stop_response_dict = site_audit_stop_response_instance.to_dict()
# create an instance of SiteAuditStopResponse from a dict
site_audit_stop_response_from_dict = SiteAuditStopResponse.from_dict(site_audit_stop_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


