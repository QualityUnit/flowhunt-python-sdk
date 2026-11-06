# AmICitedDomainUpdateRequest

Schema for updating an AmICited domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**homepage_url** | **str** |  | [optional] 
**brand_name** | **str** |  | [optional] 
**is_active** | **bool** |  | [optional] 
**sitemap_annotations_enabled** | **bool** |  | [optional] 
**tags** | **List[str]** |  | [optional] 
**alert_settings** | [**AmICitedAlertSettings**](AmICitedAlertSettings.md) |  | [optional] 
**page_query_mode** | [**PageQueryMode**](PageQueryMode.md) | Whether &#x60;page_query_parameters&#x60; lists the parameters to drop (blocklist) or the only ones to keep (allowlist). | [optional] 
**page_query_parameters** | **List[str]** | This domain&#39;s own query-parameter names, on top of the built-in tracking list. Lower-cased and deduplicated on save. | [optional] 
**trailing_slash_style** | [**TrailingSlashStyle**](TrailingSlashStyle.md) | Which of &#x60;/path&#x60; and &#x60;/path/&#x60; this domain&#39;s pages fold to. &#x60;auto&#x60; uses whichever form its own pages mostly take. | [optional] 
**crawl_headers** | **str** | Extra request headers every crawl of this domain sends, one &#x60;Name: value&#x60; per line — a Cloudflare (or other WAF) bypass header, or a custom &#x60;User-Agent&#x60; the WAF is configured to allow. Values are stored encrypted and returned only to callers allowed to update the domain; an empty string clears them. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_domain_update_request import AmICitedDomainUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDomainUpdateRequest from a JSON string
am_i_cited_domain_update_request_instance = AmICitedDomainUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedDomainUpdateRequest.to_json())

# convert the object into a dict
am_i_cited_domain_update_request_dict = am_i_cited_domain_update_request_instance.to_dict()
# create an instance of AmICitedDomainUpdateRequest from a dict
am_i_cited_domain_update_request_from_dict = AmICitedDomainUpdateRequest.from_dict(am_i_cited_domain_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


