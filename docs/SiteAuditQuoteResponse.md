# SiteAuditQuoteResponse

A priced offer to scan the domain; confirm it by ``run_id`` before it expires.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run** | [**SiteAuditRunSchema**](SiteAuditRunSchema.md) |  | 
**micro_credits_per_url** | **int** |  | 
**available_micro_credits** | **int** |  | 
**plan_max_urls** | **int** |  | 
**counted_now** | **bool** |  | 

## Example

```python
from flowhunt.models.site_audit_quote_response import SiteAuditQuoteResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditQuoteResponse from a JSON string
site_audit_quote_response_instance = SiteAuditQuoteResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditQuoteResponse.to_json())

# convert the object into a dict
site_audit_quote_response_dict = site_audit_quote_response_instance.to_dict()
# create an instance of SiteAuditQuoteResponse from a dict
site_audit_quote_response_from_dict = SiteAuditQuoteResponse.from_dict(site_audit_quote_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


