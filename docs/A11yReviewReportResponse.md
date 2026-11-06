# A11yReviewReportResponse

Accessibility-tree review for one page (homepage or arbitrary URL).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**host** | **str** |  | 
**is_homepage** | **bool** |  | [optional] [default to False]
**http_status** | **int** |  | [optional] 
**fetch_error** | **str** |  | [optional] 
**checks** | [**List[A11yCheckResultSchema]**](A11yCheckResultSchema.md) |  | [optional] [default to []]
**score** | **float** |  | 
**generated_at** | **str** |  | 
**webmcp_detected** | **bool** |  | [optional] [default to False]
**webmcp_kind** | **str** |  | [optional] [default to 'none']
**webmcp_message** | **str** |  | [optional] [default to '']
**webmcp_tools** | [**List[WebMcpToolSchema]**](WebMcpToolSchema.md) |  | [optional] [default to []]
**commerce_acp_detected** | **bool** |  | [optional] [default to False]
**commerce_ucp_detected** | **bool** |  | [optional] [default to False]
**commerce_protocols** | [**List[CommerceProtocolSchema]**](CommerceProtocolSchema.md) |  | [optional] [default to []]
**robots** | [**RobotsAnalysisSchema**](RobotsAnalysisSchema.md) |  | [optional] 
**domain_registration** | [**DomainRegistrationSchema**](DomainRegistrationSchema.md) |  | [optional] 
**tls** | [**TlsCertificateSchema**](TlsCertificateSchema.md) |  | [optional] 
**common_crawl** | [**CommonCrawlSchema**](CommonCrawlSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.a11y_review_report_response import A11yReviewReportResponse

# TODO update the JSON string below
json = "{}"
# create an instance of A11yReviewReportResponse from a JSON string
a11y_review_report_response_instance = A11yReviewReportResponse.from_json(json)
# print the JSON string representation of the object
print(A11yReviewReportResponse.to_json())

# convert the object into a dict
a11y_review_report_response_dict = a11y_review_report_response_instance.to_dict()
# create an instance of A11yReviewReportResponse from a dict
a11y_review_report_response_from_dict = A11yReviewReportResponse.from_dict(a11y_review_report_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


