# SiteAuditCorrelationSchema

One correlation between a graph measure and what a page earns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**measure** | **str** |  | 
**against** | **str** |  | 
**coefficient** | **float** |  | [optional] 
**rank_coefficient** | **float** |  | [optional] 
**pages** | **int** |  | 

## Example

```python
from flowhunt.models.site_audit_correlation_schema import SiteAuditCorrelationSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditCorrelationSchema from a JSON string
site_audit_correlation_schema_instance = SiteAuditCorrelationSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditCorrelationSchema.to_json())

# convert the object into a dict
site_audit_correlation_schema_dict = site_audit_correlation_schema_instance.to_dict()
# create an instance of SiteAuditCorrelationSchema from a dict
site_audit_correlation_schema_from_dict = SiteAuditCorrelationSchema.from_dict(site_audit_correlation_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


