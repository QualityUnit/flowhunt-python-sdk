# SiteAuditEquityBandSchema

One tenth of the pages, ordered by the link equity they hold.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**decile** | **int** |  | 
**pages** | **int** |  | 
**pagerank_share** | **float** |  | 
**avg_inbound** | **float** |  | 
**avg_click_depth** | **float** |  | [optional] 
**organic_clicks** | **int** |  | [optional] 
**organic_impressions** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_equity_band_schema import SiteAuditEquityBandSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditEquityBandSchema from a JSON string
site_audit_equity_band_schema_instance = SiteAuditEquityBandSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditEquityBandSchema.to_json())

# convert the object into a dict
site_audit_equity_band_schema_dict = site_audit_equity_band_schema_instance.to_dict()
# create an instance of SiteAuditEquityBandSchema from a dict
site_audit_equity_band_schema_from_dict = SiteAuditEquityBandSchema.from_dict(site_audit_equity_band_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


