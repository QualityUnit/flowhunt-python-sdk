# SiteAuditResponseBucketSchema

How the site answered during one slice of the scan.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **datetime** |  | 
**requests** | **int** |  | 
**failures** | **int** |  | 
**median_ms** | **int** |  | [optional] 
**p95_ms** | **int** |  | [optional] 
**max_ms** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_response_bucket_schema import SiteAuditResponseBucketSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditResponseBucketSchema from a JSON string
site_audit_response_bucket_schema_instance = SiteAuditResponseBucketSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditResponseBucketSchema.to_json())

# convert the object into a dict
site_audit_response_bucket_schema_dict = site_audit_response_bucket_schema_instance.to_dict()
# create an instance of SiteAuditResponseBucketSchema from a dict
site_audit_response_bucket_schema_from_dict = SiteAuditResponseBucketSchema.from_dict(site_audit_response_bucket_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


