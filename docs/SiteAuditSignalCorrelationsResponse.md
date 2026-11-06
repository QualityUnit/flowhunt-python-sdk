# SiteAuditSignalCorrelationsResponse

Signal associations for a run and the samples used to calculate them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**scan_date** | **date** |  | 
**traffic_since** | **date** |  | 
**traffic_until** | **date** |  | 
**urls_with_measurements** | **int** |  | 
**query_url_pairs** | **int** |  | 
**correlations** | [**List[SiteAuditSignalCorrelationSchema]**](SiteAuditSignalCorrelationSchema.md) |  | 

## Example

```python
from flowhunt.models.site_audit_signal_correlations_response import SiteAuditSignalCorrelationsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditSignalCorrelationsResponse from a JSON string
site_audit_signal_correlations_response_instance = SiteAuditSignalCorrelationsResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditSignalCorrelationsResponse.to_json())

# convert the object into a dict
site_audit_signal_correlations_response_dict = site_audit_signal_correlations_response_instance.to_dict()
# create an instance of SiteAuditSignalCorrelationsResponse from a dict
site_audit_signal_correlations_response_from_dict = SiteAuditSignalCorrelationsResponse.from_dict(site_audit_signal_correlations_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


