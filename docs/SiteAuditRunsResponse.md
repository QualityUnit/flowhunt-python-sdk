# SiteAuditRunsResponse

The domain's runs, newest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**runs** | [**List[SiteAuditRunSchema]**](SiteAuditRunSchema.md) |  | 
**count** | **int** |  | 

## Example

```python
from flowhunt.models.site_audit_runs_response import SiteAuditRunsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditRunsResponse from a JSON string
site_audit_runs_response_instance = SiteAuditRunsResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditRunsResponse.to_json())

# convert the object into a dict
site_audit_runs_response_dict = site_audit_runs_response_instance.to_dict()
# create an instance of SiteAuditRunsResponse from a dict
site_audit_runs_response_from_dict = SiteAuditRunsResponse.from_dict(site_audit_runs_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


