# AmICitedDomainResponse

Response schema for an AmICited domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** |  | 
**workspace_id** | **str** |  | 
**domain_hash** | **str** |  | 
**domain_name** | **str** |  | 
**homepage_url** | **str** |  | 
**brand_name** | **str** |  | [optional] 
**tags** | **List[str]** |  | [optional] [default to []]
**alert_settings** | [**AmICitedAlertSettings**](AmICitedAlertSettings.md) |  | [optional] 
**cms_source** | **str** |  | [optional] 
**cms_mcp_connector_ids** | **List[str]** |  | [optional] [default to []]
**is_active** | **bool** |  | 
**sitemap_annotations_enabled** | **bool** |  | 
**page_query_mode** | [**PageQueryMode**](PageQueryMode.md) |  | 
**page_query_parameters** | **List[str]** |  | 
**trailing_slash_style** | [**TrailingSlashStyle**](TrailingSlashStyle.md) |  | 
**trailing_slash_resolved** | [**TrailingSlashStyle**](TrailingSlashStyle.md) |  | [optional] 
**credit_blocked_at** | **datetime** |  | [optional] 
**crawl_header_names** | **List[str]** |  | [optional] [default to []]
**crawl_headers** | **str** |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.am_i_cited_domain_response import AmICitedDomainResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDomainResponse from a JSON string
am_i_cited_domain_response_instance = AmICitedDomainResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDomainResponse.to_json())

# convert the object into a dict
am_i_cited_domain_response_dict = am_i_cited_domain_response_instance.to_dict()
# create an instance of AmICitedDomainResponse from a dict
am_i_cited_domain_response_from_dict = AmICitedDomainResponse.from_dict(am_i_cited_domain_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


