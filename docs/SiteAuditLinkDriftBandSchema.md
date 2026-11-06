# SiteAuditLinkDriftBandSchema

One fixed 0.1-wide bucket of every internal link's ``drift_from_destination``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**range_start** | **float** |  | 
**range_end** | **float** |  | 
**links** | **int** |  | 
**avg_position** | **float** |  | [optional] 
**organic_clicks** | **int** |  | 
**organic_impressions** | **int** |  | 

## Example

```python
from flowhunt.models.site_audit_link_drift_band_schema import SiteAuditLinkDriftBandSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditLinkDriftBandSchema from a JSON string
site_audit_link_drift_band_schema_instance = SiteAuditLinkDriftBandSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditLinkDriftBandSchema.to_json())

# convert the object into a dict
site_audit_link_drift_band_schema_dict = site_audit_link_drift_band_schema_instance.to_dict()
# create an instance of SiteAuditLinkDriftBandSchema from a dict
site_audit_link_drift_band_schema_from_dict = SiteAuditLinkDriftBandSchema.from_dict(site_audit_link_drift_band_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


