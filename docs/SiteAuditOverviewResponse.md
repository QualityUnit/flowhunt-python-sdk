# SiteAuditOverviewResponse

The headline numbers of one run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run** | [**SiteAuditRunSchema**](SiteAuditRunSchema.md) |  | 
**pages_total** | **int** |  | 
**pages_html** | **int** |  | 
**pages_indexable** | **int** |  | 
**status_buckets** | **Dict[str, int]** |  | 
**pages_with_errors** | **int** |  | 
**pages_with_warnings** | **int** |  | 
**issue_counts** | [**List[SiteAuditIssueCountSchema]**](SiteAuditIssueCountSchema.md) |  | 
**internal_edges** | **int** |  | 
**external_edges** | **int** |  | 
**external_domains** | **int** |  | 
**avg_outbound_internal** | **float** |  | 
**orphan_pages** | **int** |  | 
**max_click_depth** | **int** |  | [optional] 
**depth_histogram** | **Dict[str, int]** |  | 
**hreflang_pages** | **int** |  | 
**hreflang_missing_return_pages** | **int** |  | 
**avg_response_ms** | **float** |  | [optional] 
**median_word_count** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_overview_response import SiteAuditOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditOverviewResponse from a JSON string
site_audit_overview_response_instance = SiteAuditOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditOverviewResponse.to_json())

# convert the object into a dict
site_audit_overview_response_dict = site_audit_overview_response_instance.to_dict()
# create an instance of SiteAuditOverviewResponse from a dict
site_audit_overview_response_from_dict = SiteAuditOverviewResponse.from_dict(site_audit_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


