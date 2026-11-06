# SiteAuditSignalPageSchema

One audited URL's value for the selected signal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**signal_value** | **float** |  | 
**organic_queries** | **int** |  | 
**avg_position** | **float** |  | [optional] 
**impressions** | **int** |  | [optional] 
**clicks** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_signal_page_schema import SiteAuditSignalPageSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditSignalPageSchema from a JSON string
site_audit_signal_page_schema_instance = SiteAuditSignalPageSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditSignalPageSchema.to_json())

# convert the object into a dict
site_audit_signal_page_schema_dict = site_audit_signal_page_schema_instance.to_dict()
# create an instance of SiteAuditSignalPageSchema from a dict
site_audit_signal_page_schema_from_dict = SiteAuditSignalPageSchema.from_dict(site_audit_signal_page_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


