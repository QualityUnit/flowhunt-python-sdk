# SiteAuditQuoteRequest

What the user wants scanned and how gently; priced before anything runs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requests_per_second** | **float** | How many page fetches per second the scan sends to the site. | [optional] [default to 2.0]
**concurrency** | **int** | How many fetches may be in flight at once. | [optional] [default to 2]
**max_urls** | **int** | Stop after this many URLs; the plan may lower it further. | [optional] [default to 10000]
**max_duration_minutes** | **int** | Stop after this long, whatever is left. | [optional] [default to 720]
**request_timeout_seconds** | **int** | Give up on one page after this long and count it failed. | [optional] [default to 20]
**stop_error_rate** | **float** | Stop when this share of recent fetches fail (timeouts, 5xx), so a site that is down is not charged for. | [optional] [default to 0.5]
**include_external_links** | **bool** | Store links pointing to other sites as well. | [optional] [default to True]
**include_url_patterns** | **List[str]** | Regular expressions; when given, only URLs matching one are scanned. | [optional] 
**exclude_url_patterns** | **List[str]** | Regular expressions; a URL matching any of them is skipped. | [optional] 
**repeat_every_days** | **int** | Repeat the scan on this cadence with the same settings; one of 1, 7, 14, 30, 90, or empty. | [optional] 
**scheduled_for** | **datetime** | Start at this time instead of right away (UTC). | [optional] 
**run_now_source_id** | **str** | Scheduled periodic scan whose settings are being run once now. The original schedule remains unchanged. | [optional] 
**sitemap_discovery_id** | **str** |  | [optional] 
**sitemap_urls** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_quote_request import SiteAuditQuoteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditQuoteRequest from a JSON string
site_audit_quote_request_instance = SiteAuditQuoteRequest.from_json(json)
# print the JSON string representation of the object
print(SiteAuditQuoteRequest.to_json())

# convert the object into a dict
site_audit_quote_request_dict = site_audit_quote_request_instance.to_dict()
# create an instance of SiteAuditQuoteRequest from a dict
site_audit_quote_request_from_dict = SiteAuditQuoteRequest.from_dict(site_audit_quote_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


