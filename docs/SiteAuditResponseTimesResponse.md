# SiteAuditResponseTimesResponse

The response-time timeline of one run, for the chart and its summary.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**bucket_seconds** | **int** |  | 
**buckets** | [**List[SiteAuditResponseBucketSchema]**](SiteAuditResponseBucketSchema.md) |  | 
**median_ms** | **int** |  | [optional] 
**p95_ms** | **int** |  | [optional] 
**max_ms** | **int** |  | [optional] 
**timeout_ms** | **int** |  | 

## Example

```python
from flowhunt.models.site_audit_response_times_response import SiteAuditResponseTimesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditResponseTimesResponse from a JSON string
site_audit_response_times_response_instance = SiteAuditResponseTimesResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditResponseTimesResponse.to_json())

# convert the object into a dict
site_audit_response_times_response_dict = site_audit_response_times_response_instance.to_dict()
# create an instance of SiteAuditResponseTimesResponse from a dict
site_audit_response_times_response_from_dict = SiteAuditResponseTimesResponse.from_dict(site_audit_response_times_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


