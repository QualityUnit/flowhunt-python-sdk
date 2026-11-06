# SiteAuditPageSchema

One page with its graph standing and its traffic side by side.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**status_code** | **int** |  | [optional] 
**title** | **str** |  | [optional] 
**is_indexable** | **bool** |  | [optional] 
**pagerank** | **float** |  | [optional] 
**pagerank_weighted** | **float** |  | [optional] 
**pagerank_rank** | **int** |  | [optional] 
**inbound_internal** | **int** |  | 
**inbound_unique_sources** | **int** |  | 
**outbound_internal** | **int** |  | 
**outbound_external** | **int** |  | 
**click_depth** | **int** |  | [optional] 
**is_orphan** | **bool** |  | 
**word_count** | **int** |  | [optional] 
**issue_count** | **int** |  | 
**error_count** | **int** |  | 
**organic_clicks** | **int** |  | [optional] 
**organic_impressions** | **int** |  | [optional] 
**paid_clicks** | **int** |  | [optional] 
**paid_impressions** | **int** |  | [optional] 
**in_sitemap** | **str** |  | [optional] [default to 'yes']
**organic_rank** | **int** |  | [optional] 
**link_equity_gap** | **int** |  | [optional] 
**fetched_at** | **datetime** |  | 
**response_ms** | **int** |  | [optional] 
**bytes** | **int** |  | [optional] 
**content_type** | **str** |  | [optional] 
**final_url** | **str** |  | [optional] 
**redirect_hops** | **int** |  | 
**page_type** | **str** |  | [optional] 
**content_format** | **str** |  | [optional] 
**content_angle** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_page_schema import SiteAuditPageSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditPageSchema from a JSON string
site_audit_page_schema_instance = SiteAuditPageSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditPageSchema.to_json())

# convert the object into a dict
site_audit_page_schema_dict = site_audit_page_schema_instance.to_dict()
# create an instance of SiteAuditPageSchema from a dict
site_audit_page_schema_from_dict = SiteAuditPageSchema.from_dict(site_audit_page_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


