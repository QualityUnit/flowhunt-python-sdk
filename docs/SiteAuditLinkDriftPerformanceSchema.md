# SiteAuditLinkDriftPerformanceSchema

How anchor-text drift lines up with what the destination page earns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**measured_links** | **int** |  | 
**unmeasured_links** | **int** |  | 
**bands** | [**List[SiteAuditLinkDriftBandSchema]**](SiteAuditLinkDriftBandSchema.md) |  | 
**correlations** | [**List[SiteAuditCorrelationSchema]**](SiteAuditCorrelationSchema.md) |  | 

## Example

```python
from flowhunt.models.site_audit_link_drift_performance_schema import SiteAuditLinkDriftPerformanceSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditLinkDriftPerformanceSchema from a JSON string
site_audit_link_drift_performance_schema_instance = SiteAuditLinkDriftPerformanceSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditLinkDriftPerformanceSchema.to_json())

# convert the object into a dict
site_audit_link_drift_performance_schema_dict = site_audit_link_drift_performance_schema_instance.to_dict()
# create an instance of SiteAuditLinkDriftPerformanceSchema from a dict
site_audit_link_drift_performance_schema_from_dict = SiteAuditLinkDriftPerformanceSchema.from_dict(site_audit_link_drift_performance_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


