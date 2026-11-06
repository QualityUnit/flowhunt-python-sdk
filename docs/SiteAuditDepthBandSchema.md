# SiteAuditDepthBandSchema

Every page at one click depth from the homepage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**click_depth** | **int** |  | 
**pages** | **int** |  | 
**avg_pagerank** | **float** |  | [optional] 
**avg_inbound** | **float** |  | 
**organic_clicks** | **int** |  | [optional] 
**organic_impressions** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_depth_band_schema import SiteAuditDepthBandSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditDepthBandSchema from a JSON string
site_audit_depth_band_schema_instance = SiteAuditDepthBandSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditDepthBandSchema.to_json())

# convert the object into a dict
site_audit_depth_band_schema_dict = site_audit_depth_band_schema_instance.to_dict()
# create an instance of SiteAuditDepthBandSchema from a dict
site_audit_depth_band_schema_from_dict = SiteAuditDepthBandSchema.from_dict(site_audit_depth_band_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


