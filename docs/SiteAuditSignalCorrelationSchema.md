# SiteAuditSignalCorrelationSchema

Within-query association between one page signal and organic position.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**signal** | **str** |  | 
**correlation** | **float** |  | 
**urls** | **int** |  | 
**query_url_pairs** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**position_delta** | **float** |  | 
**comparison_queries** | **int** |  | 

## Example

```python
from flowhunt.models.site_audit_signal_correlation_schema import SiteAuditSignalCorrelationSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditSignalCorrelationSchema from a JSON string
site_audit_signal_correlation_schema_instance = SiteAuditSignalCorrelationSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditSignalCorrelationSchema.to_json())

# convert the object into a dict
site_audit_signal_correlation_schema_dict = site_audit_signal_correlation_schema_instance.to_dict()
# create an instance of SiteAuditSignalCorrelationSchema from a dict
site_audit_signal_correlation_schema_from_dict = SiteAuditSignalCorrelationSchema.from_dict(site_audit_signal_correlation_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


