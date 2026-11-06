# SiteAuditInternalLinksResponse

How one domain's internal links are spread, and what they earn.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**scan_date** | **date** |  | 
**traffic_since** | **date** |  | 
**traffic_until** | **date** |  | 
**pages** | **int** |  | 
**internal_links** | **int** |  | 
**internal_links_body** | **int** |  | [optional] [default to 0]
**linked_pages** | **int** |  | 
**avg_outbound_internal** | **float** |  | 
**avg_outbound_internal_body** | **float** |  | [optional] [default to 0.0]
**median_outbound_internal** | **int** |  | [optional] 
**orphan_pages** | **int** |  | 
**pages_without_outbound** | **int** |  | 
**median_click_depth** | **int** |  | [optional] 
**max_click_depth** | **int** |  | [optional] 
**broken_internal_links** | **int** |  | 
**equity_bands** | [**List[SiteAuditEquityBandSchema]**](SiteAuditEquityBandSchema.md) |  | 
**equity_gini** | **float** |  | [optional] 
**equity_top_decile_share** | **float** |  | [optional] 
**depth_bands** | [**List[SiteAuditDepthBandSchema]**](SiteAuditDepthBandSchema.md) |  | 
**correlations** | [**List[SiteAuditCorrelationSchema]**](SiteAuditCorrelationSchema.md) |  | 
**opportunities** | [**List[SiteAuditLinkOpportunitySchema]**](SiteAuditLinkOpportunitySchema.md) |  | 
**points** | [**List[SiteAuditLinkPointSchema]**](SiteAuditLinkPointSchema.md) |  | 
**placements** | [**List[SiteAuditPlacementCountSchema]**](SiteAuditPlacementCountSchema.md) |  | 
**drift_performance** | [**SiteAuditLinkDriftPerformanceSchema**](SiteAuditLinkDriftPerformanceSchema.md) |  | 

## Example

```python
from flowhunt.models.site_audit_internal_links_response import SiteAuditInternalLinksResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditInternalLinksResponse from a JSON string
site_audit_internal_links_response_instance = SiteAuditInternalLinksResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditInternalLinksResponse.to_json())

# convert the object into a dict
site_audit_internal_links_response_dict = site_audit_internal_links_response_instance.to_dict()
# create an instance of SiteAuditInternalLinksResponse from a dict
site_audit_internal_links_response_from_dict = SiteAuditInternalLinksResponse.from_dict(site_audit_internal_links_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


